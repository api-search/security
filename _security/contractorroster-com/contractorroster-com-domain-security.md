---
api_specs:
- filename: contractorroster-com-billing-api-openapi.yml
  format: yaml
  label: ContractorRoster Billing API
  slug: contractorroster-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractorroster-com/openapi/contractorroster-com-billing-api-openapi.yml
- filename: contractorroster-com-contractors-api-openapi.yml
  format: yaml
  label: ContractorRoster Contractors API
  slug: contractorroster-com-contractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractorroster-com/openapi/contractorroster-com-contractors-api-openapi.yml
- filename: contractorroster-com-coverage-api-openapi.yml
  format: yaml
  label: ContractorRoster Coverage API
  slug: contractorroster-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractorroster-com/openapi/contractorroster-com-coverage-api-openapi.yml
- filename: contractorroster-com-reference-api-openapi.yml
  format: yaml
  label: ContractorRoster Reference API
  slug: contractorroster-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractorroster-com/openapi/contractorroster-com-reference-api-openapi.yml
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
  dnssec_validated: false
  domain: contractorroster.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 22:03:51 2027 GMT
  host: contractorroster.com
  hsts: true
  hsts_max_age: 31536000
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
name: ContractorRoster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ContractorRoster, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: ContractorRoster
provider_slug: contractorroster-com
slug: contractorroster-com-domain-security
source_filename: contractorroster-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contractorroster.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:03:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: contractorroster.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contractorroster-com/security/contractorroster-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Contractors
- Business Data
- Licensing Records
- Lead Generation
- Data Enrichment
- MCP
- Construction
---
