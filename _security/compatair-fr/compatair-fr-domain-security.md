---
api_specs:
- filename: compatair-fr-changefeed-api-openapi.yml
  format: yaml
  label: CompatAir Changefeed API
  slug: compatair-fr-changefeed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatair-fr/openapi/compatair-fr-changefeed-api-openapi.yml
- filename: compatair-fr-compatibility-api-openapi.yml
  format: yaml
  label: CompatAir Compatibility API
  slug: compatair-fr-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatair-fr/openapi/compatair-fr-compatibility-api-openapi.yml
- filename: compatair-fr-evidence-api-openapi.yml
  format: yaml
  label: CompatAir Evidence API
  slug: compatair-fr-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatair-fr/openapi/compatair-fr-evidence-api-openapi.yml
- filename: compatair-fr-search-api-openapi.yml
  format: yaml
  label: CompatAir Search API
  slug: compatair-fr-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatair-fr/openapi/compatair-fr-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: compatair.fr
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 14:37:13 2027 GMT
  host: compatair.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CompatAir Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CompatAir, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: CompatAir
provider_slug: compatair-fr
slug: compatair-fr-domain-security
source_filename: compatair-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: compatair.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 14:37:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: compatair.fr\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/compatair-fr/security/compatair-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Air Compressors
- Pneumatic Tools
- Compatibility
- Product Data
- Industrial Equipment
- MCP
- France
---
