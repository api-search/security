---
api_specs:
- filename: tailscale-devices-api-openapi.yml
  format: yaml
  label: Tailscale Devices API
  slug: tailscale-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-devices-api-openapi.yml
- filename: tailscale-dns-api-openapi.yml
  format: yaml
  label: Tailscale DNS API
  slug: tailscale-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-dns-api-openapi.yml
- filename: tailscale-invites-api-openapi.yml
  format: yaml
  label: Tailscale Invites API
  slug: tailscale-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-invites-api-openapi.yml
- filename: tailscale-keys-api-openapi.yml
  format: yaml
  label: Tailscale Keys API
  slug: tailscale-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-keys-api-openapi.yml
- filename: tailscale-logging-api-openapi.yml
  format: yaml
  label: Tailscale Logging API
  slug: tailscale-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-logging-api-openapi.yml
- filename: tailscale-policy-api-openapi.yml
  format: yaml
  label: Tailscale Policy API
  slug: tailscale-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-policy-api-openapi.yml
- filename: tailscale-tailnet-api-openapi.yml
  format: yaml
  label: Tailscale Tailnet API
  slug: tailscale-tailnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-tailnet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild ";"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tailscale.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: tailscale.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 03:49:32 2027 GMT
  host: api.tailscale.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tailscale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tailscale, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tailscale
provider_slug: tailscale
slug: tailscale-domain-security
source_filename: tailscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tailscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tailscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 03:49:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tailscale.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \";\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tailscale/security/tailscale-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- VPN
- Mesh Networking
- Wire Guard
- Zero Trust
- Networking
- Identity
---
