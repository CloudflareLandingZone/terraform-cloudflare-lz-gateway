# terraform-cloudflare-lz-gateway

Gateway policies, account settings and the inspection root CA.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `gateway` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "gateway" {
  source  = "CloudflareLandingZone/lz-gateway/cloudflare"
  version = "~> 1.0"

  account_id = "0123456789abcdef0123456789abcdef"

  # At least one policy per builder, so the per-type action and selector checks
  # all run.
  # Precedences are unique account-wide, as Cloudflare requires.
  policies = [
    {
      name       = "Block security threats"
      type       = "dns"
      action     = "block"
      precedence = 10
      match = {
        security_category_ids = [68, 80]
      }
      settings = {
        block_page_enabled = true
      }
    },
    {
      name       = "Block outbound SMTP"
      type       = "network"
      action     = "block"
      precedence = 20
      match = {
        destination_ports = [25]
        protocols         = ["tcp"]
      }
    },
    {
      name       = "Block executable downloads"
      type       = "http"
      action     = "block"
      precedence = 30
      match = {
        download_file_types = ["exe"]
      }
    },
    {
      # A Gateway list referenced by UUID - the zerotrust_list module's id output.
      name       = "Block listed domains"
      type       = "dns"
      action     = "block"
      precedence = 40
      match = {
        domain_list_ids = ["00000000-0000-4000-8000-000000000001"]
      }
    },
    {
      # An application type rather than an application: 16 is Cloudflare's
      # "Do Not Inspect" type, so new members are bypassed without a change here.
      name       = "Do not inspect application types"
      type       = "http"
      action     = "off"
      precedence = 50
      match = {
        application_type_ids = [16]
      }
    },
    {
      # An internal domain answered by private DNS servers reached through a
      # tunnel or mesh, rather than by Gateway's public resolution.
      name       = "Resolve internal domain privately"
      type       = "resolver"
      action     = "resolve"
      precedence = 60
      match = {
        domains = ["corp.example"]
      }
      settings = {
        dns_resolvers = {
          ipv4 = [
            { ip = "10.0.0.53", route_through_private_network = true },
            { ip = "10.0.1.53", route_through_private_network = true },
          ]
        }
      }
    },
    {
      # Traffic to a provider that allow-lists source addresses leaves from the
      # account's dedicated egress IPs. Documentation ranges stand in for them.
      name       = "Egress via dedicated IPs to allow-listed provider"
      type       = "egress"
      action     = "egress"
      precedence = 70
      match = {
        destination_ip_cidrs = ["198.51.100.0/24"]
      }
      settings = {
        egress = {
          ipv4          = "203.0.113.10"
          ipv6          = "2001:db8:1:2::/64"
          ipv4_fallback = "203.0.113.20"
        }
      }
    },
    {
      # The catch-all Cloudflare advises before dedicated IPs are assigned:
      # everything else keeps the default shared egress addresses.
      name       = "Default egress for all other traffic"
      type       = "egress"
      action     = "egress"
      precedence = 80
      match = {
        protocols = ["tcp", "udp", "icmp"]
      }
    },
  ]

  # TLS decryption on, so the HTTP policy passes the uninspected-policy guard;
  # the managed CA is generated here rather than named by ID.
  settings = {
    tls_decrypt  = { enabled = true }
    activity_log = { enabled = true }
  }

  inspection_certificate = {}
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
