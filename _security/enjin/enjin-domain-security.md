---
api_specs:
- filename: enjin-openapi-openapi.json
  format: json
  label: Enjin Openapi API
  slug: enjin-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enjin/openapi/_original/enjin-openapi-openapi.json
description: ''
domains:
- caa:
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: enjin.io
  spf: true
hosts:
- cert_expires: Jan 19 20:48:15 2027 GMT
  host: enjin.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Enjin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enjin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Enjin
provider_slug: enjin
slug: enjin-domain-security
source_filename: enjin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: enjin.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 20:48:15 2027 GMT\n  hsts: null\ndomains:\n- domain: enjin.io\n  dnssec: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enjin/security/enjin-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Blockchain
- Gaming
- NFT
---
