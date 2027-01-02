---
api_specs:
- filename: mealdb-categories-php-api-openapi.yml
  format: yaml
  label: TheMealDB Categories.php API
  slug: mealdb-categories-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-categories-php-api-openapi.yml
- filename: mealdb-filter-php-api-openapi.yml
  format: yaml
  label: TheMealDB Filter.php API
  slug: mealdb-filter-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-filter-php-api-openapi.yml
- filename: mealdb-list-php-api-openapi.yml
  format: yaml
  label: TheMealDB List.php API
  slug: mealdb-list-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-list-php-api-openapi.yml
- filename: mealdb-lookup-php-api-openapi.yml
  format: yaml
  label: TheMealDB Lookup.php API
  slug: mealdb-lookup-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-lookup-php-api-openapi.yml
- filename: mealdb-premium-api-openapi.yml
  format: yaml
  label: TheMealDB Premium API
  slug: mealdb-premium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-premium-api-openapi.yml
- filename: mealdb-random-php-api-openapi.yml
  format: yaml
  label: TheMealDB Random.php API
  slug: mealdb-random-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-random-php-api-openapi.yml
- filename: mealdb-search-php-api-openapi.yml
  format: yaml
  label: TheMealDB Search.php API
  slug: mealdb-search-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-search-php-api-openapi.yml
- filename: mealdb-discovery-api-openapi.yml
  format: yaml
  label: TheMealDB Discovery API
  slug: mealdb-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-discovery-api-openapi.yml
- filename: mealdb-filter-api-openapi.yml
  format: yaml
  label: TheMealDB Filter API
  slug: mealdb-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-filter-api-openapi.yml
- filename: mealdb-lists-api-openapi.yml
  format: yaml
  label: TheMealDB Lists API
  slug: mealdb-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-lists-api-openapi.yml
- filename: mealdb-lookup-api-openapi.yml
  format: yaml
  label: TheMealDB Lookup API
  slug: mealdb-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-lookup-api-openapi.yml
- filename: mealdb-search-api-openapi.yml
  format: yaml
  label: TheMealDB Search API
  slug: mealdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-search-api-openapi.yml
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
  domain: themealdb.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 05:04:37 2027 GMT
  host: www.themealdb.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TheMealDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheMealDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TheMealDB
provider_slug: mealdb
slug: mealdb-domain-security
source_filename: mealdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.themealdb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:04:37 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: themealdb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mealdb/security/mealdb-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Food
- Recipes
- Meals
- Cooking
- Ingredients
- Cuisine
- Open Data
---
