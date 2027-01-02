---
api_specs:
- filename: free-cocktail-api-filter-api-openapi.yml
  format: yaml
  label: Free Cocktail API Filter API
  slug: free-cocktail-api-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-filter-api-openapi.yml
- filename: free-cocktail-api-lookup-api-openapi.yml
  format: yaml
  label: Free Cocktail API Lookup API
  slug: free-cocktail-api-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-lookup-api-openapi.yml
- filename: free-cocktail-api-search-api-openapi.yml
  format: yaml
  label: Free Cocktail API Search API
  slug: free-cocktail-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-search-api-openapi.yml
- filename: free-cocktail-api-discovery-api-openapi.yml
  format: yaml
  label: Free Cocktail API Discovery API
  slug: free-cocktail-api-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-discovery-api-openapi.yml
- filename: free-cocktail-api-lists-api-openapi.yml
  format: yaml
  label: Free Cocktail API Lists API
  slug: free-cocktail-api-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-lists-api-openapi.yml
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
name: Free Cocktail API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Free Cocktail API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Free Cocktail API
provider_slug: free-cocktail-api
slug: free-cocktail-api-domain-security
source_filename: free-cocktail-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thecocktaildb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 07:57:31 2027 GMT\n  hsts: false\ndomains:\n- domain: thecocktaildb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/free-cocktail-api/security/free-cocktail-api-domain-security.yml
summary_line: TLSv1.3
tags:
- Beverages
- Cocktails
- Drinks
- Ingredients
- Recipes
---
