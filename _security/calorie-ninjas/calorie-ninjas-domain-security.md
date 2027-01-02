---
api_specs:
- filename: calorie-ninjas-imagetextnutrition-api-openapi.yml
  format: yaml
  label: CalorieNinjas Imagetextnutrition API
  slug: calorie-ninjas-imagetextnutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calorie-ninjas/openapi/calorie-ninjas-imagetextnutrition-api-openapi.yml
- filename: calorie-ninjas-nutrition-api-openapi.yml
  format: yaml
  label: CalorieNinjas Nutrition API
  slug: calorie-ninjas-nutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calorie-ninjas/openapi/calorie-ninjas-nutrition-api-openapi.yml
- filename: calorie-ninjas-recipe-api-openapi.yml
  format: yaml
  label: CalorieNinjas Recipe API
  slug: calorie-ninjas-recipe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calorie-ninjas/openapi/calorie-ninjas-recipe-api-openapi.yml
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
  domain: calorieninjas.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: www.calorieninjas.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: calorieninjas.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.calorieninjas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CalorieNinjas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CalorieNinjas, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: CalorieNinjas
provider_slug: calorie-ninjas
slug: calorie-ninjas-domain-security
source_filename: calorie-ninjas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.calorieninjas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: false\n- host: calorieninjas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: false\n- host: api.calorieninjas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: calorieninjas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/calorie-ninjas/security/calorie-ninjas-domain-security.yml
summary_line: TLSv1.3
tags:
- Beverages
- Food
- Image Recognition
- Nutrition
- Recipes
---
