---
api_specs:
- filename: shelfatlas-com-chains-api-openapi.yml
  format: yaml
  label: shelfatlas-com Chains API
  slug: shelfatlas-com-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-chains-api-openapi.yml
- filename: shelfatlas-com-mcp-api-openapi.yml
  format: yaml
  label: shelfatlas-com MCP API
  slug: shelfatlas-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-mcp-api-openapi.yml
- filename: shelfatlas-com-observations-api-openapi.yml
  format: yaml
  label: shelfatlas-com Observations API
  slug: shelfatlas-com-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-observations-api-openapi.yml
- filename: shelfatlas-com-observedprices-api-openapi.yml
  format: yaml
  label: shelfatlas-com Observed Prices API
  slug: shelfatlas-com-observedprices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-observedprices-api-openapi.yml
- filename: shelfatlas-com-offers-api-openapi.yml
  format: yaml
  label: shelfatlas-com Offers API
  slug: shelfatlas-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-offers-api-openapi.yml
- filename: shelfatlas-com-price-history-api-openapi.yml
  format: yaml
  label: shelfatlas-com Price history API
  slug: shelfatlas-com-price-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-price-history-api-openapi.yml
- filename: shelfatlas-com-products-api-openapi.yml
  format: yaml
  label: shelfatlas-com Products API
  slug: shelfatlas-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-products-api-openapi.yml
- filename: shelfatlas-com-seoterms-api-openapi.yml
  format: yaml
  label: shelfatlas-com Seo Terms API
  slug: shelfatlas-com-seoterms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-seoterms-api-openapi.yml
- filename: shelfatlas-com-stats-api-openapi.yml
  format: yaml
  label: shelfatlas-com Stats API
  slug: shelfatlas-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-stats-api-openapi.yml
- filename: shelfatlas-com-stores-api-openapi.yml
  format: yaml
  label: shelfatlas-com Stores API
  slug: shelfatlas-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelfatlas-com/openapi/shelfatlas-com-stores-api-openapi.yml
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
  domain: shelfatlas.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 11:51:32 2027 GMT
  host: shelfatlas.com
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
- cert_expires: Feb 11 11:51:17 2027 GMT
  host: api.shelfatlas.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: shelfatlas-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for shelfatlas-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: shelfatlas-com
provider_slug: shelfatlas-com
slug: shelfatlas-com-domain-security
source_filename: shelfatlas-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shelfatlas.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:51:32 2027 GMT\n  hsts: false\n- host: api.shelfatlas.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:51:17 2027 GMT\n  hsts: false\ndomains:\n- domain: shelfatlas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shelfatlas-com/security/shelfatlas-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Grocery
- Denmark
- Retail
---
