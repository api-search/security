---
api_specs:
- filename: coinstats-openapi.yml
  format: yaml
  label: CoinStats Public API
  slug: coinstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinstats/openapi/coinstats-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@coinstats.app"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  domain: coinstats.app
  spf: true
hosts:
- cert_expires: Feb 12 12:45:09 2027 GMT
  host: coinstats.app
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 12 12:45:09 2027 GMT
  host: api.coinstats.app
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 12 12:45:09 2027 GMT
  host: mcp.coinstats.app
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CoinStats Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoinStats, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CoinStats
provider_slug: coinstats
slug: coinstats-domain-security
source_filename: coinstats-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coinstats.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:45:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.coinstats.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:45:09 2027 GMT\n  hsts: null\n- host: mcp.coinstats.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:45:09 2027 GMT\n  hsts: null\ndomains:\n- domain: coinstats.app\n  dnssec: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@coinstats.app\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coinstats/security/coinstats-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Public APIs
- Crypto Tracker
- DeFi
- NFT
- Exchange Integration
- Market Data
- Wallets
- MCP
---
