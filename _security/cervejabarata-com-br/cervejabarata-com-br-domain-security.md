---
api_specs:
- filename: cervejabarata-com-br-datasets-api-openapi.yml
  format: yaml
  label: Cerveja Barata Datasets API
  slug: cervejabarata-com-br-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cervejabarata-com-br/openapi/cervejabarata-com-br-datasets-api-openapi.yml
- filename: cervejabarata-com-br-mcp-api-openapi.yml
  format: yaml
  label: Cerveja Barata MCP API
  slug: cervejabarata-com-br-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cervejabarata-com-br/openapi/cervejabarata-com-br-mcp-api-openapi.yml
- filename: cervejabarata-com-br-public-api-openapi.yml
  format: yaml
  label: Cerveja Barata Public API
  slug: cervejabarata-com-br-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cervejabarata-com-br/openapi/cervejabarata-com-br-public-api-openapi.yml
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
  domain: cervejabarata.com.br
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 13:22:22 2027 GMT
  host: cervejabarata.com.br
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
name: Cerveja Barata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cerveja Barata, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cerveja Barata
provider_slug: cervejabarata-com-br
slug: cervejabarata-com-br-domain-security
source_filename: cervejabarata-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cervejabarata.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:22:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cervejabarata.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cervejabarata-com-br/security/cervejabarata-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Beer
- Price Comparison
- Brazil
- Salvador
- Lauro DE Freitas
---
