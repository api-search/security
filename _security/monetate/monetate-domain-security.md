---
api_specs:
- filename: monetate-data-api-openapi.yml
  format: yaml
  label: Monetate Data API
  slug: monetate-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monetate/openapi/monetate-data-api-openapi.yml
- filename: monetate-metadata-api-openapi.yml
  format: yaml
  label: Monetate Metadata API
  slug: monetate-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monetate/openapi/monetate-metadata-api-openapi.yml
- filename: monetate-decision-api-openapi.yml
  format: yaml
  label: Monetate Decision API
  slug: monetate-decision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monetate/openapi/monetate-decision-api-openapi.yml
- filename: monetate-product-catalog-api-openapi.yml
  format: yaml
  label: Monetate Product Catalog API
  slug: monetate-product-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monetate/openapi/monetate-product-catalog-api-openapi.yml
- filename: monetate-schema-api-openapi.yml
  format: yaml
  label: Monetate Schema API
  slug: monetate-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monetate/openapi/monetate-schema-api-openapi.yml
- filename: monetate-token-api-openapi.yml
  format: yaml
  label: Monetate Token API
  slug: monetate-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monetate/openapi/monetate-token-api-openapi.yml
- filename: monetate-upload-api-openapi.yml
  format: yaml
  label: Monetate Upload API
  slug: monetate-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monetate/openapi/monetate-upload-api-openapi.yml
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
  domain: monetate.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: monetate.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 22 04:03:34 2027 GMT
  host: monetate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 20:07:44 2027 GMT
  host: developer.monetate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: engine.monetate.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Monetate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monetate, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Monetate
provider_slug: monetate
slug: monetate-domain-security
source_filename: monetate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monetate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:03:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.monetate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:07:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: engine.monetate.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: monetate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: monetate.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monetate/security/monetate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Personalization
- Experience Optimization
- A/B Testing
- E-Commerce
- Product Recommendations
- Personalized Search
- Marketing
- Customer Data
- Retail
- Decision Engine
---
