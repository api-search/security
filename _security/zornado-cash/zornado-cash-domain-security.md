---
api_specs:
- filename: zornado-cash-direct-api-openapi.yml
  format: yaml
  label: Zornado Direct API
  slug: zornado-cash-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-direct-api-openapi.yml
- filename: zornado-cash-policy-api-openapi.yml
  format: yaml
  label: Zornado Policy API
  slug: zornado-cash-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-policy-api-openapi.yml
- filename: zornado-cash-quotes-api-openapi.yml
  format: yaml
  label: Zornado Quotes API
  slug: zornado-cash-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-quotes-api-openapi.yml
- filename: zornado-cash-rates-xml-api-openapi.yml
  format: yaml
  label: Zornado Rates.xml API
  slug: zornado-cash-rates-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-rates-xml-api-openapi.yml
- filename: zornado-cash-route-api-openapi.yml
  format: yaml
  label: Zornado Route API
  slug: zornado-cash-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-route-api-openapi.yml
- filename: zornado-cash-well-known-api-openapi.yml
  format: yaml
  label: Zornado .well Known API
  slug: zornado-cash-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zornado.cash
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 22:08:46 2027 GMT
  host: zornado.cash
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
name: Zornado Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zornado, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Zornado
provider_slug: zornado-cash
slug: zornado-cash-domain-security
source_filename: zornado-cash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zornado.cash\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 22:08:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zornado.cash\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zornado-cash/security/zornado-cash-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Swap
- Monero
- Zcash
- Privacy
- MCP
- Agents
---
