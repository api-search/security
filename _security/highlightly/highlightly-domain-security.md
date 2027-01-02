---
api_specs:
- filename: highlightly-catalog-api-openapi.yml
  format: yaml
  label: Highlightly Catalog API
  slug: highlightly-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlightly/openapi/highlightly-catalog-api-openapi.yml
- filename: highlightly-highlights-api-openapi.yml
  format: yaml
  label: Highlightly Highlights API
  slug: highlightly-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlightly/openapi/highlightly-highlights-api-openapi.yml
- filename: highlightly-matches-api-openapi.yml
  format: yaml
  label: Highlightly Matches API
  slug: highlightly-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlightly/openapi/highlightly-matches-api-openapi.yml
- filename: highlightly-odds-api-openapi.yml
  format: yaml
  label: Highlightly Odds API
  slug: highlightly-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlightly/openapi/highlightly-odds-api-openapi.yml
- filename: highlightly-standings-api-openapi.yml
  format: yaml
  label: Highlightly Standings API
  slug: highlightly-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlightly/openapi/highlightly-standings-api-openapi.yml
- filename: highlightly-statistics-api-openapi.yml
  format: yaml
  label: Highlightly Statistics API
  slug: highlightly-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlightly/openapi/highlightly-statistics-api-openapi.yml
- filename: highlightly-teams-api-openapi.yml
  format: yaml
  label: Highlightly Teams API
  slug: highlightly-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highlightly/openapi/highlightly-teams-api-openapi.yml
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
  domain: highlightly.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 04:10:21 2027 GMT
  host: highlightly.net
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 14 04:10:21 2027 GMT
  host: sports.highlightly.net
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Highlightly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Highlightly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Highlightly
provider_slug: highlightly
slug: highlightly-domain-security
source_filename: highlightly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: highlightly.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:10:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sports.highlightly.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:10:21 2027 GMT\n  hsts: null\ndomains:\n- domain: highlightly.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/highlightly/security/highlightly-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Sports
- Sports Data
- Live Scores
- Odds
- Highlights
---
