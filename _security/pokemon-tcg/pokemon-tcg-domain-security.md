---
api_specs:
- filename: pokemon-tcg-cards-api-openapi.yml
  format: yaml
  label: Pokémon TCG API Cards API
  slug: pokemon-tcg-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokemon-tcg/openapi/pokemon-tcg-cards-api-openapi.yml
- filename: pokemon-tcg-metadata-api-openapi.yml
  format: yaml
  label: Pokémon TCG API Metadata API
  slug: pokemon-tcg-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokemon-tcg/openapi/pokemon-tcg-metadata-api-openapi.yml
- filename: pokemon-tcg-sets-api-openapi.yml
  format: yaml
  label: Pokémon TCG API Sets API
  slug: pokemon-tcg-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokemon-tcg/openapi/pokemon-tcg-sets-api-openapi.yml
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
  domain: pokemontcg.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 09:29:03 2027 GMT
  host: pokemontcg.io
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
- cert_expires: Feb  3 09:29:03 2027 GMT
  host: docs.pokemontcg.io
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
- cert_expires: Feb  3 09:29:03 2027 GMT
  host: api.pokemontcg.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pokémon TCG API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pokémon TCG API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pokémon TCG API
provider_slug: pokemon-tcg
slug: pokemon-tcg-domain-security
source_filename: pokemon-tcg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pokemontcg.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:29:03 2027 GMT\n  hsts: false\n- host: docs.pokemontcg.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:29:03 2027 GMT\n  hsts: false\n- host: api.pokemontcg.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:29:03 2027 GMT\n  hsts: null\ndomains:\n- domain: pokemontcg.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pokemon-tcg/security/pokemon-tcg-domain-security.yml
summary_line: TLSv1.3
tags:
- Pokemon
- Trading Cards
- TCG
- Gaming
- Card Games
- Collectibles
- Card Prices
---
