---
api_specs:
- filename: dynamic-yield-api-only-api-openapi.yml
  format: yaml
  label: Dynamic Yield API only API
  slug: dynamic-yield-api-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamic-yield/openapi/dynamic-yield-api-only-api-openapi.yml
- filename: dynamic-yield-experience-apis-api-openapi.yml
  format: yaml
  label: Dynamic Yield Experience APIs API
  slug: dynamic-yield-experience-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamic-yield/openapi/dynamic-yield-experience-apis-api-openapi.yml
- filename: dynamic-yield-product-data-api-openapi.yml
  format: yaml
  label: Dynamic Yield Product Data API
  slug: dynamic-yield-product-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamic-yield/openapi/dynamic-yield-product-data-api-openapi.yml
- filename: dynamic-yield-profile-anywhere-api-openapi.yml
  format: yaml
  label: Dynamic Yield Profile Anywhere API
  slug: dynamic-yield-profile-anywhere-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamic-yield/openapi/dynamic-yield-profile-anywhere-api-openapi.yml
- filename: dynamic-yield-user-data-api-api-openapi.yml
  format: yaml
  label: Dynamic Yield User Data API
  slug: dynamic-yield-user-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamic-yield/openapi/dynamic-yield-user-data-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dynamicyield.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - microsoft
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dy.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 22:02:39 2027 GMT
  host: www.dynamicyield.com
  hsts: null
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
- cert_expires: Feb 23 06:45:54 2027 GMT
  host: dy.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: dy-api.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dynamic Yield Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dynamic Yield, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dynamic Yield
provider_slug: dynamic-yield
slug: dynamic-yield-domain-security
source_filename: dynamic-yield-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dynamicyield.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:02:39 2027 GMT\n  hsts: null\n- host: dy.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:45:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dy-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dynamicyield.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: dy.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dynamic-yield/security/dynamic-yield-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud
- Personalization
- Experience Optimization
- Recommendations
- A/B Testing
- Search
- E-Commerce
- Retail
- Machine Learning
- MACH
- Mastercard
---
