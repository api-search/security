---
api_specs:
- filename: realuptime-io-openapi-generated.yml
  format: yaml
  label: RealUptime API
  slug: realuptime-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realuptime-io/openapi/_ae-authored/realuptime-io-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: realuptime.io
  spf: true
hosts:
- cert_expires: Feb 17 06:37:17 2027 GMT
  host: realuptime.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RealUptime Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RealUptime, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RealUptime
provider_slug: realuptime-io
slug: realuptime-io-domain-security
source_filename: realuptime-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realuptime.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 06:37:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: realuptime.io\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realuptime-io/security/realuptime-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Monitoring
- Uptime
- Status Pages
- Error Tracking
- MSP
---
