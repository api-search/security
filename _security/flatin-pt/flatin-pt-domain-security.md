---
api_specs:
- filename: flatin-pt-public-api-openapi.yml
  format: yaml
  label: flatin.pt Public API
  slug: flatin-pt-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatin-pt/openapi/flatin-pt-public-api-openapi.yml
- filename: flatin-pt-actions-api-openapi.yml
  format: yaml
  label: flatin.pt Actions API
  slug: flatin-pt-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatin-pt/openapi/flatin-pt-actions-api-openapi.yml
- filename: flatin-pt-places-api-openapi.yml
  format: yaml
  label: flatin.pt Places API
  slug: flatin-pt-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flatin-pt/openapi/flatin-pt-places-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flatin.pt
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 03:53:31 2027 GMT
  host: flatin.pt
  hsts: true
  hsts_max_age: 15552000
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
name: flatin.pt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for flatin.pt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: flatin.pt
provider_slug: flatin-pt
slug: flatin-pt-domain-security
source_filename: flatin-pt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flatin.pt\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 03:53:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: flatin.pt\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flatin-pt/security/flatin-pt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Property Tax
- Tax
- IMI
- IMT
- Stamp Duty
- Portugal
- Open Data
- Government Data
- Fiscal Data
- MCP
- AI Agents
---
