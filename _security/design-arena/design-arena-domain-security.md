---
api_specs:
- filename: design-arena-discovery-api-openapi.yml
  format: yaml
  label: Design Arena Discovery API
  slug: design-arena-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/design-arena/openapi/design-arena-discovery-api-openapi.yml
- filename: design-arena-leaderboard-api-openapi.yml
  format: yaml
  label: Design Arena Leaderboard API
  slug: design-arena-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/design-arena/openapi/design-arena-leaderboard-api-openapi.yml
- filename: design-arena-models-api-openapi.yml
  format: yaml
  label: Design Arena Models API
  slug: design-arena-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/design-arena/openapi/design-arena-models-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: designarena.ai
  spf: true
hosts:
- cert_expires: Feb  6 01:21:33 2027 GMT
  host: www.designarena.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Design Arena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Design Arena, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Design Arena
provider_slug: design-arena
slug: design-arena-domain-security
source_filename: design-arena-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.designarena.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 01:21:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: designarena.ai\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/design-arena/security/design-arena-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- Benchmarking
- Leaderboards
- Model Evaluation
- Crowdsourcing
---
