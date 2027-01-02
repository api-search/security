---
api_specs:
- filename: cidenetwork-com-openapi.yml
  format: yaml
  label: CIDE Business & Ecosystem API
  slug: cide-business-ecosystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cidenetwork-com/openapi/cidenetwork-com-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: true
  domain: cidenetwork.com
  spf: true
hosts:
- cert_expires: Mar  2 17:17:12 2027 GMT
  host: cidenetwork.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CIDE Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CIDE Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: CIDE Network
provider_slug: cidenetwork-com
slug: cidenetwork-com-domain-security
source_filename: cidenetwork-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cidenetwork.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:17:12 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: cidenetwork.com\n  dnssec: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cidenetwork-com/security/cidenetwork-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Layer 1
- Decentralized Exchange
- Crypto Wallet
- Web3
- Smart Contracts
- Testnet
---
