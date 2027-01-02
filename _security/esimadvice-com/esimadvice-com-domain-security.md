---
api_specs:
- filename: esimadvice-com-countries-api-openapi.yml
  format: yaml
  label: eSIMAdvice Countries API
  slug: esimadvice-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-countries-api-openapi.yml
- filename: esimadvice-com-freshness-json-api-openapi.yml
  format: yaml
  label: eSIMAdvice Freshness.json API
  slug: esimadvice-com-freshness-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-freshness-json-api-openapi.yml
- filename: esimadvice-com-mcp-api-openapi.yml
  format: yaml
  label: eSIMAdvice MCP API
  slug: esimadvice-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-mcp-api-openapi.yml
- filename: esimadvice-com-price-index-csv-api-openapi.yml
  format: yaml
  label: eSIMAdvice Price Index.csv API
  slug: esimadvice-com-price-index-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-price-index-csv-api-openapi.yml
- filename: esimadvice-com-price-index-json-api-openapi.yml
  format: yaml
  label: eSIMAdvice Price Index.json API
  slug: esimadvice-com-price-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-price-index-json-api-openapi.yml
- filename: esimadvice-com-providers-api-openapi.yml
  format: yaml
  label: eSIMAdvice Providers API
  slug: esimadvice-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-providers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: esimadvice.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 19:26:26 2027 GMT
  host: esimadvice.com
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
name: eSIMAdvice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for eSIMAdvice, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: eSIMAdvice
provider_slug: esimadvice-com
slug: esimadvice-com-domain-security
source_filename: esimadvice-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: esimadvice.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:26:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: esimadvice.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/esimadvice-com/security/esimadvice-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Travel
- eSIM
- Data
- Free
---
