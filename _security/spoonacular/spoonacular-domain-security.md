---
api_specs:
- filename: spoonacular-ingredients-api-openapi.yml
  format: yaml
  label: Spoonacular Ingredients API
  slug: spoonacular-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoonacular/openapi/spoonacular-ingredients-api-openapi.yml
- filename: spoonacular-meal-planning-api-openapi.yml
  format: yaml
  label: Spoonacular Meal Planning API
  slug: spoonacular-meal-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoonacular/openapi/spoonacular-meal-planning-api-openapi.yml
- filename: spoonacular-menu-items-api-openapi.yml
  format: yaml
  label: Spoonacular Menu Items API
  slug: spoonacular-menu-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoonacular/openapi/spoonacular-menu-items-api-openapi.yml
- filename: spoonacular-misc-api-openapi.yml
  format: yaml
  label: Spoonacular Misc API
  slug: spoonacular-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoonacular/openapi/spoonacular-misc-api-openapi.yml
- filename: spoonacular-products-api-openapi.yml
  format: yaml
  label: Spoonacular Products API
  slug: spoonacular-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoonacular/openapi/spoonacular-products-api-openapi.yml
- filename: spoonacular-recipes-api-openapi.yml
  format: yaml
  label: Spoonacular Recipes API
  slug: spoonacular-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoonacular/openapi/spoonacular-recipes-api-openapi.yml
- filename: spoonacular-wine-api-openapi.yml
  format: yaml
  label: Spoonacular Wine API
  slug: spoonacular-wine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoonacular/openapi/spoonacular-wine-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: spoonacular.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: Feb 13 21:40:48 2027 GMT
  host: spoonacular.com
  hsts: false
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
- cert_expires: Feb 13 21:40:48 2027 GMT
  host: api.spoonacular.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Spoonacular Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spoonacular, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Spoonacular
provider_slug: spoonacular
slug: spoonacular-domain-security
source_filename: spoonacular-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spoonacular.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:40:48 2027 GMT\n  hsts: false\n- host: api.spoonacular.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:40:48 2027 GMT\n  hsts: null\ndomains:\n- domain: spoonacular.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spoonacular/security/spoonacular-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Restaurant
- Food and Beverage
- Recipes
- Nutrition
- Meal Planning
- Public APIs
---
