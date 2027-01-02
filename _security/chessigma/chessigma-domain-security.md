---
api_specs:
- filename: chessigma-daily-puzzle-api-openapi.yml
  format: yaml
  label: Chessigma Daily Puzzle API
  slug: chessigma-daily-puzzle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessigma/openapi/chessigma-daily-puzzle-api-openapi.yml
- filename: chessigma-elo-calculator-api-openapi.yml
  format: yaml
  label: Chessigma Elo Calculator API
  slug: chessigma-elo-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessigma/openapi/chessigma-elo-calculator-api-openapi.yml
- filename: chessigma-game-api-openapi.yml
  format: yaml
  label: Chessigma Game API
  slug: chessigma-game-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessigma/openapi/chessigma-game-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chessigma.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan  1 10:42:18 2027 GMT
  host: www.chessigma.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chessigma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chessigma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Chessigma
provider_slug: chessigma
slug: chessigma-domain-security
source_filename: chessigma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chessigma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 10:42:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chessigma.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chessigma/security/chessigma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Chess
- Free
- No Auth
---
