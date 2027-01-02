---
api_specs:
- filename: best-buy-products-api-openapi.yml
  format: yaml
  label: Best Buy Products API
  slug: best-buy-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/best-buy/openapi/best-buy-products-api-openapi.yml
- filename: best-buy-recommendations-api-openapi.yml
  format: yaml
  label: Best Buy Recommendations API
  slug: best-buy-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/best-buy/openapi/best-buy-recommendations-api-openapi.yml
- filename: best-buy-stores-api-openapi.yml
  format: yaml
  label: Best Buy Stores API
  slug: best-buy-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/best-buy/openapi/best-buy-stores-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bestbuy.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - globalsign
  - google
  - openai
hosts:
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: www.bestbuy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 05:20:03 2027 GMT
  host: api.bestbuy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Best Buy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Best Buy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Best Buy
provider_slug: best-buy
slug: best-buy-domain-security
source_filename: best-buy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bestbuy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: null\n- host: api.bestbuy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 26 05:20:03 2027 GMT\n  hsts: null\ndomains:\n- domain: bestbuy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/best-buy/security/best-buy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fortune 100
- Retail
- Consumer Electronics
- E-Commerce
- Product
- Stores
---
