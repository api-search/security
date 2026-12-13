---
api_specs:
- filename: tradehand-com-openapi-generated.yml
  format: yaml
  label: Tradehand API
  slug: tradehand-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradehand-com/openapi/_ae-authored/tradehand-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-29'
    index:
    - alpn:
      - h2
      target: tradehand.com
    published: true
  dnssec: false
  domain: tradehand.com
  spf: true
hosts:
- cert_expires: Jan 20 11:14:06 2027 GMT
  host: tradehand.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tradehand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tradehand, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tradehand
provider_slug: tradehand-com
slug: tradehand-com-domain-security
source_filename: tradehand-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradehand.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:14:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tradehand.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: true\n    index:\n    - target: tradehand.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/tradehand-com/security/tradehand-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Homeowners
- Tradespeople
- United Kingdom
- Services
---
