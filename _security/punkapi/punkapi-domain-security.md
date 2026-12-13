---
api_specs:
- filename: punkapi-beers-api-openapi.yml
  format: yaml
  label: Punk API Beers API
  slug: punkapi-beers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/punkapi/openapi/punkapi-beers-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: punkapi.com
  spf: false
hosts:
- host: punkapi.com
  https: false
- host: api.punkapi.com
  https: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Punk API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Punk API, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Punk API
provider_slug: punkapi
slug: punkapi-domain-security
source_filename: punkapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: punkapi.com\n  https: false\n- host: api.punkapi.com\n  https: false\ndomains:\n- domain: punkapi.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/punkapi/security/punkapi-domain-security.yml
summary_line: DNSSEC
tags:
- Food and Beverage
- Beer
- BrewDog
- DIY Dog
- Recipes
- Open Source
- Public APIs
- REST
- Deprecated
- Defunct
---
