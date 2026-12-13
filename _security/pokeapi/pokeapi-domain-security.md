---
api_specs:
- filename: pokeapi-berries-api-openapi.yml
  format: yaml
  label: PokéAPI Berries API
  slug: pokeapi-berries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-berries-api-openapi.yml
- filename: pokeapi-contests-api-openapi.yml
  format: yaml
  label: PokéAPI Contests API
  slug: pokeapi-contests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-contests-api-openapi.yml
- filename: pokeapi-encounters-api-openapi.yml
  format: yaml
  label: PokéAPI Encounters API
  slug: pokeapi-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-encounters-api-openapi.yml
- filename: pokeapi-evolution-api-openapi.yml
  format: yaml
  label: PokéAPI Evolution API
  slug: pokeapi-evolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-evolution-api-openapi.yml
- filename: pokeapi-games-api-openapi.yml
  format: yaml
  label: PokéAPI Games API
  slug: pokeapi-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-games-api-openapi.yml
- filename: pokeapi-items-api-openapi.yml
  format: yaml
  label: PokéAPI Items API
  slug: pokeapi-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-items-api-openapi.yml
- filename: pokeapi-locations-api-openapi.yml
  format: yaml
  label: PokéAPI Locations API
  slug: pokeapi-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-locations-api-openapi.yml
- filename: pokeapi-machines-api-openapi.yml
  format: yaml
  label: PokéAPI Machines API
  slug: pokeapi-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-machines-api-openapi.yml
- filename: pokeapi-moves-api-openapi.yml
  format: yaml
  label: PokéAPI Moves API
  slug: pokeapi-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-moves-api-openapi.yml
- filename: pokeapi-utility-api-openapi.yml
  format: yaml
  label: PokéAPI Utility API
  slug: pokeapi-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-utility-api-openapi.yml
- filename: pokeapi-pokemon-api-openapi.yml
  format: yaml
  label: PokéAPI Pokémon API
  slug: pokeapi-pokemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-pokemon-api-openapi.yml
- filename: pokeapi-pok-mon-api-openapi.yml
  format: yaml
  label: PokéAPI Pokémon API
  slug: pokeapi-pok-mon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeapi/openapi/pokeapi-pok-mon-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: pokeapi.co
  spf: true
hosts:
- cert_expires: Mar  3 02:22:49 2027 GMT
  host: pokeapi.co
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  3 02:22:49 2027 GMT
  host: beta.pokeapi.co
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PokéAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PokéAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PokéAPI
provider_slug: pokeapi
slug: pokeapi-domain-security
source_filename: pokeapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pokeapi.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:22:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: beta.pokeapi.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:22:49 2027 GMT\n  hsts: null\ndomains:\n- domain: pokeapi.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pokeapi/security/pokeapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pokémon
- Open Source
- Open Data
- REST
- GraphQL
- Gaming
- Educational
- Community
---
