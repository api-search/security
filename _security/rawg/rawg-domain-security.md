---
api_specs:
- filename: rawg-creator-roles-api-openapi.yml
  format: yaml
  label: RAWG Creator Roles API
  slug: rawg-creator-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawg/openapi/rawg-creator-roles-api-openapi.yml
- filename: rawg-creators-api-openapi.yml
  format: yaml
  label: RAWG Creators API
  slug: rawg-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawg/openapi/rawg-creators-api-openapi.yml
- filename: rawg-developers-api-openapi.yml
  format: yaml
  label: RAWG Developers API
  slug: rawg-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawg/openapi/rawg-developers-api-openapi.yml
- filename: rawg-games-api-openapi.yml
  format: yaml
  label: RAWG Games API
  slug: rawg-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawg/openapi/rawg-games-api-openapi.yml
- filename: rawg-genres-api-openapi.yml
  format: yaml
  label: RAWG Genres API
  slug: rawg-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawg/openapi/rawg-genres-api-openapi.yml
- filename: rawg-platforms-api-openapi.yml
  format: yaml
  label: RAWG Platforms API
  slug: rawg-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawg/openapi/rawg-platforms-api-openapi.yml
- filename: rawg-publishers-api-openapi.yml
  format: yaml
  label: RAWG Publishers API
  slug: rawg-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawg/openapi/rawg-publishers-api-openapi.yml
- filename: rawg-stores-api-openapi.yml
  format: yaml
  label: RAWG Stores API
  slug: rawg-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawg/openapi/rawg-stores-api-openapi.yml
- filename: rawg-tags-api-openapi.yml
  format: yaml
  label: RAWG Tags API
  slug: rawg-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawg/openapi/rawg-tags-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: rawg.io
  spf: true
hosts:
- cert_expires: Feb  4 10:35:23 2027 GMT
  host: rawg.io
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  4 10:35:23 2027 GMT
  host: api.rawg.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RAWG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RAWG, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RAWG
provider_slug: rawg
slug: rawg-domain-security
source_filename: rawg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rawg.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:35:23 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.rawg.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:35:23 2027 GMT\n  hsts: null\ndomains:\n- domain: rawg.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rawg/security/rawg-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Database
- Entertainment
- Game Discovery
- Games
- Gaming
- Metadata
- Video Games
---
