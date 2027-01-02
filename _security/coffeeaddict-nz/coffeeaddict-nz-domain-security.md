---
api_specs:
- filename: coffeeaddict-nz-beans-json-api-openapi.yml
  format: yaml
  label: Coffee Addict Beans.json API
  slug: coffeeaddict-nz-beans-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coffeeaddict-nz/openapi/coffeeaddict-nz-beans-json-api-openapi.yml
- filename: coffeeaddict-nz-deals-json-api-openapi.yml
  format: yaml
  label: Coffee Addict Deals.json API
  slug: coffeeaddict-nz-deals-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coffeeaddict-nz/openapi/coffeeaddict-nz-deals-json-api-openapi.yml
- filename: coffeeaddict-nz-roasters-json-api-openapi.yml
  format: yaml
  label: Coffee Addict Roasters.json API
  slug: coffeeaddict-nz-roasters-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coffeeaddict-nz/openapi/coffeeaddict-nz-roasters-json-api-openapi.yml
- filename: coffeeaddict-nz-subscriptions-json-api-openapi.yml
  format: yaml
  label: Coffee Addict Subscriptions.json API
  slug: coffeeaddict-nz-subscriptions-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coffeeaddict-nz/openapi/coffeeaddict-nz-subscriptions-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coffeeaddict.nz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 04:15:51 2027 GMT
  host: coffeeaddict.nz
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
name: Coffee Addict Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coffee Addict, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Coffee Addict
provider_slug: coffeeaddict-nz
slug: coffeeaddict-nz-domain-security
source_filename: coffeeaddict-nz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coffeeaddict.nz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:15:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: coffeeaddict.nz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coffeeaddict-nz/security/coffeeaddict-nz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Coffee
- Price Comparison
- New Zealand
- Open Data
- Retail
- MCP
---
