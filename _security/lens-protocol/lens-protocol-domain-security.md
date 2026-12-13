---
api_specs:
- filename: lens-protocol-openapi-generated.yml
  format: yaml
  label: Lens Protocol API
  slug: lens-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lens-protocol/openapi/_ae-authored/lens-protocol-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: lens.xyz
  spf: true
- caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: npmjs.com
  spf: true
hosts:
- cert_expires: Jan 25 12:05:51 2027 GMT
  host: lens.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 25 18:05:23 2027 GMT
  host: api.lens.xyz
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 06:08:58 2027 GMT
  host: www.npmjs.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lens Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lens Protocol, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lens Protocol
provider_slug: lens-protocol
slug: lens-protocol-domain-security
source_filename: lens-protocol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lens.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:05:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lens.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:05:23 2027 GMT\n  hsts: false\n- host: www.npmjs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:08:58 2027 GMT\n  hsts: null\ndomains:\n- domain: lens.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: npmjs.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lens-protocol/security/lens-protocol-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Lens Protocol
- Onchain Social
- Web3
- Social Graph
- Polygon
- Lens Chain
- zkEVM
- GraphQL
- Smart Contracts
- Decentralized Identity
---
