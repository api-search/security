---
api_specs:
- filename: pools-fka-withfriends-openapi-generated.yml
  format: yaml
  label: Pools Public Events API
  slug: pools-public-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pools-fka-withfriends/openapi/_ae-authored/pools-fka-withfriends-openapi-generated.yml
- filename: pools-fka-withfriends-openapi-generated.yml
  format: yaml
  label: Pools Organization Events API
  slug: pools-organization-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pools-fka-withfriends/openapi/_ae-authored/pools-fka-withfriends-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pools.events
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 11 17:15:44 2027 GMT
  host: pools.events
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pools
provider_slug: pools-fka-withfriends
slug: pools-fka-withfriends-domain-security
source_filename: pools-fka-withfriends-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pools.events\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 17:15:44 2027 GMT\n  hsts: false\ndomains:\n- domain: pools.events\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pools-fka-withfriends/security/pools-fka-withfriends-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Event
- Ticketing
- Membership
- Community
- MCP
- Non-Profit
- Arts
---
