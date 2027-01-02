---
api_specs:
- filename: lots-team-openapi.yml
  format: yaml
  label: LotsTeam API
  slug: lots-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lots-team/openapi/lots-team-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: lots.team
  spf: false
hosts:
- cert_expires: Mar  7 08:40:59 2027 GMT
  host: lots.team
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 08:40:59 2027 GMT
  host: api.lots.team
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LotsTeam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LotsTeam, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: LotsTeam
provider_slug: lots-team
slug: lots-team-domain-security
source_filename: lots-team-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lots.team\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:40:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lots.team\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:40:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lots.team\n  dnssec: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lots-team/security/lots-team-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Product Ops
- Artificial Intelligence
- Feedback
- Software-as-a-Service
- Startups
---
