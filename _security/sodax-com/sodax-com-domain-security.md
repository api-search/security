---
api_specs:
- filename: sodax-com-openapi-generated.yml
  format: yaml
  label: sodax-com API
  slug: sodax-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sodax-com/openapi/_ae-authored/sodax-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: sodax.com
  spf: true
hosts:
- cert_expires: Dec 28 21:47:08 2026 GMT
  host: sodax.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: sodax-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sodax-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: sodax-com
provider_slug: sodax-com
slug: sodax-com-domain-security
source_filename: sodax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sodax.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 21:47:08 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sodax.com\n  dnssec: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sodax-com/security/sodax-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DeFi
- Cross-Chain
- Liquidity
- Trading
- Lending
- Wallets
---
