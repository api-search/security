---
api_specs:
- filename: cometeer-collections-api-openapi.yml
  format: yaml
  label: Cometeer Collections API
  slug: cometeer-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometeer/openapi/cometeer-collections-api-openapi.yml
- filename: cometeer-products-api-openapi.yml
  format: yaml
  label: Cometeer Products API
  slug: cometeer-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometeer/openapi/cometeer-products-api-openapi.yml
- filename: cometeer-search-api-openapi.yml
  format: yaml
  label: Cometeer Search API
  slug: cometeer-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cometeer/openapi/cometeer-search-api-openapi.yml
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
  domain: cometeer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 20:18:16 2027 GMT
  host: cometeer.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cometeer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cometeer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cometeer
provider_slug: cometeer
slug: cometeer-domain-security
source_filename: cometeer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cometeer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:18:16 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: cometeer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cometeer/security/cometeer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Coffee
- Food and Beverage
- E-Commerce
- Direct to Consumer
- Retail
- Subscription
- Agentic Commerce
- Shopify
- MCP
---
