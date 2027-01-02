---
api_specs:
- filename: nutrical-solution-ltd-entity-api-openapi.yml
  format: yaml
  label: Nutrical Solution Ltd Entity API
  slug: nutrical-solution-ltd-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutrical-solution-ltd/openapi/nutrical-solution-ltd-entity-api-openapi.yml
- filename: nutrical-solution-ltd-ingredients-api-openapi.yml
  format: yaml
  label: Nutrical Solution Ltd Ingredients API
  slug: nutrical-solution-ltd-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutrical-solution-ltd/openapi/nutrical-solution-ltd-ingredients-api-openapi.yml
- filename: nutrical-solution-ltd-meal-plans-api-openapi.yml
  format: yaml
  label: Nutrical Solution Ltd Meal Plans API
  slug: nutrical-solution-ltd-meal-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutrical-solution-ltd/openapi/nutrical-solution-ltd-meal-plans-api-openapi.yml
- filename: nutrical-solution-ltd-metadata-api-openapi.yml
  format: yaml
  label: Nutrical Solution Ltd Metadata API
  slug: nutrical-solution-ltd-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutrical-solution-ltd/openapi/nutrical-solution-ltd-metadata-api-openapi.yml
- filename: nutrical-solution-ltd-recipe-categories-api-openapi.yml
  format: yaml
  label: Nutrical Solution Ltd Recipe Categories API
  slug: nutrical-solution-ltd-recipe-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutrical-solution-ltd/openapi/nutrical-solution-ltd-recipe-categories-api-openapi.yml
- filename: nutrical-solution-ltd-recipes-api-openapi.yml
  format: yaml
  label: Nutrical Solution Ltd Recipes API
  slug: nutrical-solution-ltd-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutrical-solution-ltd/openapi/nutrical-solution-ltd-recipes-api-openapi.yml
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
  domain: nutrical.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 06:41:06 2027 GMT
  host: www.nutrical.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 21 20:28:03 2027 GMT
  host: docs.nutrical.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: api.nutrical.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nutrical Solution Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nutrical Solution, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nutrical Solution
provider_slug: nutrical-solution-ltd
slug: nutrical-solution-ltd-domain-security
source_filename: nutrical-solution-ltd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nutrical.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:41:06 2027 GMT\n  hsts: false\n- host: docs.nutrical.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 20:28:03 2027 GMT\n  hsts: null\n- host: api.nutrical.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nutrical.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nutrical-solution-ltd/security/nutrical-solution-ltd-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Food
- Nutrition
- Health
- Recipes
- Meal Plans
- Food Labeling
- Compliance
- Restaurant
- GCC
---
