---
api_specs:
- filename: price-lab-authentication-api-openapi.yml
  format: yaml
  label: Price Lab Authentication API
  slug: price-lab-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/price-lab/openapi/price-lab-authentication-api-openapi.yml
- filename: price-lab-categories-api-openapi.yml
  format: yaml
  label: Price Lab Categories API
  slug: price-lab-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/price-lab/openapi/price-lab-categories-api-openapi.yml
- filename: price-lab-competitor-pricing-api-openapi.yml
  format: yaml
  label: Price Lab Competitor Pricing API
  slug: price-lab-competitor-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/price-lab/openapi/price-lab-competitor-pricing-api-openapi.yml
- filename: price-lab-data-import-api-openapi.yml
  format: yaml
  label: Price Lab Data Import API
  slug: price-lab-data-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/price-lab/openapi/price-lab-data-import-api-openapi.yml
- filename: price-lab-electronic-price-tags-api-openapi.yml
  format: yaml
  label: Price Lab Electronic Price Tags API
  slug: price-lab-electronic-price-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/price-lab/openapi/price-lab-electronic-price-tags-api-openapi.yml
- filename: price-lab-price-management-api-openapi.yml
  format: yaml
  label: Price Lab Price Management API
  slug: price-lab-price-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/price-lab/openapi/price-lab-price-management-api-openapi.yml
- filename: price-lab-products-api-openapi.yml
  format: yaml
  label: Price Lab Products API
  slug: price-lab-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/price-lab/openapi/price-lab-products-api-openapi.yml
- filename: price-lab-recommendations-api-openapi.yml
  format: yaml
  label: Price Lab Recommendations API
  slug: price-lab-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/price-lab/openapi/price-lab-recommendations-api-openapi.yml
- filename: price-lab-users-api-openapi.yml
  format: yaml
  label: Price Lab Users API
  slug: price-lab-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/price-lab/openapi/price-lab-users-api-openapi.yml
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
  domain: pricelabsolutions.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 18 09:46:53 2027 GMT
  host: pricelabsolutions.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: price-lab.readme.io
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
- host: backend.pricelab.com.pe
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Price Lab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Price Lab, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Price Lab
provider_slug: price-lab
slug: price-lab-domain-security
source_filename: price-lab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pricelabsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 09:46:53 2027 GMT\n  hsts: false\n- host: price-lab.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: backend.pricelab.com.pe\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pricelabsolutions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/price-lab/security/price-lab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Pricing
- Retail
- E-Commerce
- Competitive Intelligence
- Price Optimization
- Artificial Intelligence
- Electronic Shelf Labels
- Latin America
---
