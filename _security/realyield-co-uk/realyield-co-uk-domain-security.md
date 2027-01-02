---
api_specs:
- filename: realyield-co-uk-data-api-openapi.yml
  format: yaml
  label: RealYield Data API
  slug: realyield-co-uk-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realyield-co-uk/openapi/realyield-co-uk-data-api-openapi.yml
- filename: realyield-co-uk-mcp-api-openapi.yml
  format: yaml
  label: RealYield MCP API
  slug: realyield-co-uk-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realyield-co-uk/openapi/realyield-co-uk-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: realyield.co.uk
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Jan 27 05:45:12 2027 GMT
  host: realyield.co.uk
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 27 05:45:12 2027 GMT
  host: www.realyield.co.uk
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RealYield Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RealYield, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: RealYield
provider_slug: realyield-co-uk
slug: realyield-co-uk-domain-security
source_filename: realyield-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realyield.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:45:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.realyield.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:45:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: realyield.co.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realyield-co-uk/security/realyield-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Calculators
- Guides
- Templates
- UK Landlords
- Property Yield
- Tax Guidance
- Tenancy Documents
---
