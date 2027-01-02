---
api_specs:
- filename: yu-gi-oh-archetypes-api-openapi.yml
  format: yaml
  label: YGOPRODeck Archetypes API
  slug: yu-gi-oh-archetypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yu-gi-oh/openapi/yu-gi-oh-archetypes-api-openapi.yml
- filename: yu-gi-oh-card-sets-api-openapi.yml
  format: yaml
  label: YGOPRODeck Card Sets API
  slug: yu-gi-oh-card-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yu-gi-oh/openapi/yu-gi-oh-card-sets-api-openapi.yml
- filename: yu-gi-oh-cards-api-openapi.yml
  format: yaml
  label: YGOPRODeck Cards API
  slug: yu-gi-oh-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yu-gi-oh/openapi/yu-gi-oh-cards-api-openapi.yml
- filename: yu-gi-oh-database-api-openapi.yml
  format: yaml
  label: YGOPRODeck Database API
  slug: yu-gi-oh-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yu-gi-oh/openapi/yu-gi-oh-database-api-openapi.yml
- filename: yu-gi-oh-reference-data-api-openapi.yml
  format: yaml
  label: YGOPRODeck Reference Data API
  slug: yu-gi-oh-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yu-gi-oh/openapi/yu-gi-oh-reference-data-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: ygoprodeck.com
  spf: true
hosts:
- cert_expires: Feb 25 14:48:22 2027 GMT
  host: ygoprodeck.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  9 05:22:18 2027 GMT
  host: db.ygoprodeck.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: YGOPRODeck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YGOPRODeck, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: YGOPRODeck
provider_slug: yu-gi-oh
slug: yu-gi-oh-domain-security
source_filename: yu-gi-oh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ygoprodeck.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:48:22 2027 GMT\n  hsts: false\n- host: db.ygoprodeck.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:22:18 2027 GMT\n  hsts: false\ndomains:\n- domain: ygoprodeck.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yu-gi-oh/security/yu-gi-oh-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Games
- Trading Card Games
- Yu Gi Oh
- Card Database
- Open Data
- Community API
- Public APIs
---
