---
api_specs:
- filename: openmenu-analytics-api-openapi.yml
  format: yaml
  label: OpenMenu Analytics API
  slug: openmenu-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-analytics-api-openapi.yml
- filename: openmenu-deals-api-openapi.yml
  format: yaml
  label: OpenMenu Deals API
  slug: openmenu-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-deals-api-openapi.yml
- filename: openmenu-ingredients-api-openapi.yml
  format: yaml
  label: OpenMenu Ingredients API
  slug: openmenu-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-ingredients-api-openapi.yml
- filename: openmenu-restaurants-api-openapi.yml
  format: yaml
  label: OpenMenu Restaurants API
  slug: openmenu-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-restaurants-api-openapi.yml
- filename: openmenu-search-api-openapi.yml
  format: yaml
  label: OpenMenu Search API
  slug: openmenu-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmenu/openapi/openmenu-search-api-openapi.yml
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
  domain: openmenu.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 08:41:36 2027 GMT
  host: openmenu.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 08:41:36 2027 GMT
  host: www.openmenu.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenMenu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenMenu, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: OpenMenu
provider_slug: openmenu
slug: openmenu-domain-security
source_filename: openmenu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openmenu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:41:36 2027 GMT\n  hsts: null\n- host: www.openmenu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:41:36 2027 GMT\n  hsts: null\ndomains:\n- domain: openmenu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openmenu/security/openmenu-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Restaurant
- Menus
- Menu Data
- Search
- Nutrition
- Structured Data
---
