---
api_specs:
- filename: mikmak-authentication-api-openapi.yml
  format: yaml
  label: MikMak Authentication API
  slug: mikmak-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-authentication-api-openapi.yml
- filename: mikmak-availabilities-api-openapi.yml
  format: yaml
  label: MikMak Availabilities API
  slug: mikmak-availabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-availabilities-api-openapi.yml
- filename: mikmak-cart-api-openapi.yml
  format: yaml
  label: MikMak Cart API
  slug: mikmak-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-cart-api-openapi.yml
- filename: mikmak-custom-reports-api-openapi.yml
  format: yaml
  label: MikMak Custom Reports API
  slug: mikmak-custom-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-custom-reports-api-openapi.yml
- filename: mikmak-experiences-api-openapi.yml
  format: yaml
  label: MikMak Experiences API
  slug: mikmak-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-experiences-api-openapi.yml
- filename: mikmak-facet-api-openapi.yml
  format: yaml
  label: MikMak Facet API
  slug: mikmak-facet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-facet-api-openapi.yml
- filename: mikmak-historical-pricing-reports-api-openapi.yml
  format: yaml
  label: MikMak Historical Pricing Reports API
  slug: mikmak-historical-pricing-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-historical-pricing-reports-api-openapi.yml
- filename: mikmak-offers-api-openapi.yml
  format: yaml
  label: MikMak Offers API
  slug: mikmak-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-offers-api-openapi.yml
- filename: mikmak-product-api-openapi.yml
  format: yaml
  label: MikMak Product API
  slug: mikmak-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-product-api-openapi.yml
- filename: mikmak-product-search-api-openapi.yml
  format: yaml
  label: MikMak Product Search API
  slug: mikmak-product-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-product-search-api-openapi.yml
- filename: mikmak-shoppable-recipe-reports-api-openapi.yml
  format: yaml
  label: MikMak Shoppable Recipe Reports API
  slug: mikmak-shoppable-recipe-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mikmak/openapi/mikmak-shoppable-recipe-reports-api-openapi.yml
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
  domain: mikmak.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mikmak.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 17:29:55 2027 GMT
  host: www.mikmak.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  5 10:14:05 2027 GMT
  host: docs.mikmak.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: mcp.mikmak.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MikMak Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MikMak, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MikMak
provider_slug: mikmak
slug: mikmak-domain-security
source_filename: mikmak-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mikmak.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:29:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mikmak.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 10:14:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.mikmak.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: mikmak.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mikmak.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mikmak/security/mikmak-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Commerce
- E-Commerce
- Multi-Channel
- Retail Media
- Where to Buy
- Shoppable Media
- Product Availability
- MCP
- Agent-Native
- Reporting
- Consumer Packaged Goods
---
