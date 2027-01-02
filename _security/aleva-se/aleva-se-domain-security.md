---
api_specs:
- filename: aleva-se-aviation-api-openapi.yml
  format: yaml
  label: Aleva Aviation API
  slug: aleva-se-aviation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-aviation-api-openapi.yml
- filename: aleva-se-courts-api-openapi.yml
  format: yaml
  label: Aleva Courts API
  slug: aleva-se-courts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-courts-api-openapi.yml
- filename: aleva-se-domains-api-openapi.yml
  format: yaml
  label: Aleva Domains API
  slug: aleva-se-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-domains-api-openapi.yml
- filename: aleva-se-economy-api-openapi.yml
  format: yaml
  label: Aleva Economy API
  slug: aleva-se-economy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-economy-api-openapi.yml
- filename: aleva-se-energy-api-openapi.yml
  format: yaml
  label: Aleva Energy API
  slug: aleva-se-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-energy-api-openapi.yml
- filename: aleva-se-foods-api-openapi.yml
  format: yaml
  label: Aleva Foods API
  slug: aleva-se-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-foods-api-openapi.yml
- filename: aleva-se-jobs-api-openapi.yml
  format: yaml
  label: Aleva Jobs API
  slug: aleva-se-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-jobs-api-openapi.yml
- filename: aleva-se-medicines-api-openapi.yml
  format: yaml
  label: Aleva Medicines API
  slug: aleva-se-medicines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-medicines-api-openapi.yml
- filename: aleva-se-municipalities-api-openapi.yml
  format: yaml
  label: Aleva Municipalities API
  slug: aleva-se-municipalities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-municipalities-api-openapi.yml
- filename: aleva-se-rates-api-openapi.yml
  format: yaml
  label: Aleva Rates API
  slug: aleva-se-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-rates-api-openapi.yml
- filename: aleva-se-riksdag-api-openapi.yml
  format: yaml
  label: Aleva Riksdag API
  slug: aleva-se-riksdag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-riksdag-api-openapi.yml
- filename: aleva-se-stats-api-openapi.yml
  format: yaml
  label: Aleva Stats API
  slug: aleva-se-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-stats-api-openapi.yml
- filename: aleva-se-sweden-api-openapi.yml
  format: yaml
  label: Aleva Sweden API
  slug: aleva-se-sweden-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-sweden-api-openapi.yml
- filename: aleva-se-tourism-api-openapi.yml
  format: yaml
  label: Aleva Tourism API
  slug: aleva-se-tourism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-tourism-api-openapi.yml
- filename: aleva-se-trains-api-openapi.yml
  format: yaml
  label: Aleva Trains API
  slug: aleva-se-trains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-trains-api-openapi.yml
- filename: aleva-se-weather-api-openapi.yml
  format: yaml
  label: Aleva Weather API
  slug: aleva-se-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-weather-api-openapi.yml
- filename: aleva-se-web-api-openapi.yml
  format: yaml
  label: Aleva Web API
  slug: aleva-se-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aleva-se/openapi/aleva-se-web-api-openapi.yml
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
  domain: aleva.se
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 01:50:40 2027 GMT
  host: aleva.se
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 06:27:31 2027 GMT
  host: api.aleva.se
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 00:13:32 2027 GMT
  host: dev-api.aleva.se
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aleva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aleva, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Aleva
provider_slug: aleva-se
slug: aleva-se-domain-security
source_filename: aleva-se-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aleva.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 01:50:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.aleva.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:27:31 2027 GMT\n  hsts: null\n- host: dev-api.aleva.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 00:13:32 2027 GMT\n  hsts: null\ndomains:\n- domain: aleva.se\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aleva-se/security/aleva-se-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Swedish
- Data Infrastructure
- Artificial Intelligence
- Open Data
- Government Data
---
