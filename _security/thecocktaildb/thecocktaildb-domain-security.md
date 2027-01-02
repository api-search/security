---
api_specs:
- filename: thecocktaildb-filter-api-openapi.yml
  format: yaml
  label: TheCocktailDB Filter API
  slug: thecocktaildb-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecocktaildb/openapi/thecocktaildb-filter-api-openapi.yml
- filename: thecocktaildb-list-api-openapi.yml
  format: yaml
  label: TheCocktailDB List API
  slug: thecocktaildb-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecocktaildb/openapi/thecocktaildb-list-api-openapi.yml
- filename: thecocktaildb-lookup-api-openapi.yml
  format: yaml
  label: TheCocktailDB Lookup API
  slug: thecocktaildb-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecocktaildb/openapi/thecocktaildb-lookup-api-openapi.yml
- filename: thecocktaildb-search-api-openapi.yml
  format: yaml
  label: TheCocktailDB Search API
  slug: thecocktaildb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecocktaildb/openapi/thecocktaildb-search-api-openapi.yml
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
  domain: thecocktaildb.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 07:57:31 2027 GMT
  host: www.thecocktaildb.com
  hsts: false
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
name: TheCocktailDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheCocktailDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TheCocktailDB
provider_slug: thecocktaildb
slug: thecocktaildb-domain-security
source_filename: thecocktaildb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thecocktaildb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 07:57:31 2027 GMT\n  hsts: false\ndomains:\n- domain: thecocktaildb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thecocktaildb/security/thecocktaildb-domain-security.yml
summary_line: TLSv1.3
tags:
- Cocktails
- Drinks
- Recipes
- Food and Beverage
- Open Data
---
