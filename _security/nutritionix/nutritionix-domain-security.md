---
api_specs:
- filename: nutritionix-brands-api-openapi.yml
  format: yaml
  label: Nutritionix Brands API
  slug: nutritionix-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutritionix/openapi/nutritionix-brands-api-openapi.yml
- filename: nutritionix-item-api-openapi.yml
  format: yaml
  label: Nutritionix Item API
  slug: nutritionix-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutritionix/openapi/nutritionix-item-api-openapi.yml
- filename: nutritionix-natural-language-api-openapi.yml
  format: yaml
  label: Nutritionix Natural Language API
  slug: nutritionix-natural-language-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutritionix/openapi/nutritionix-natural-language-api-openapi.yml
- filename: nutritionix-search-api-openapi.yml
  format: yaml
  label: Nutritionix Search API
  slug: nutritionix-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutritionix/openapi/nutritionix-search-api-openapi.yml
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
  domain: nutritionix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 02:49:17 2027 GMT
  host: www.nutritionix.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 09:37:43 2027 GMT
  host: developer.nutritionix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 02:49:17 2027 GMT
  host: trackapi.nutritionix.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nutritionix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nutritionix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Nutritionix
provider_slug: nutritionix
slug: nutritionix-domain-security
source_filename: nutritionix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nutritionix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 02:49:17 2027 GMT\n  hsts: false\n- host: developer.nutritionix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:37:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: trackapi.nutritionix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 02:49:17 2027 GMT\n  hsts: false\ndomains:\n- domain: nutritionix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nutritionix/security/nutritionix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Health
- Nutrition
- Food
- Fitness
- Public APIs
- Food and Beverage
---
