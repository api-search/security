---
api_specs:
- filename: sweetsaverfare-com-api-openapi.json
  format: json
  label: Sweet Saver Fare Public API API
  slug: sweet-saver-fare-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetsaverfare-com/openapi/_original/sweetsaverfare-com-api-openapi.json
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sweetsaverfare.com
  spf: true
hosts:
- cert_expires: Feb  3 14:35:09 2027 GMT
  host: sweetsaverfare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sweet Saver Fare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sweet Saver Fare, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sweet Saver Fare
provider_slug: sweetsaverfare-com
slug: sweetsaverfare-com-domain-security
source_filename: sweetsaverfare-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sweetsaverfare.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:35:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sweetsaverfare.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sweetsaverfare-com/security/sweetsaverfare-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Transportation
- Ferry
- Fare Comparison
- BC
---
