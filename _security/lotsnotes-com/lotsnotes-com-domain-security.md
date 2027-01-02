---
api_specs:
- filename: lotsnotes-com-openapi.yml
  format: yaml
  label: LotsNotes API
  slug: lotsnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotsnotes-com/openapi/lotsnotes-com-openapi.yml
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
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: lotsnotes.com
  spf: false
hosts:
- cert_expires: Mar  7 07:11:28 2027 GMT
  host: lotsnotes.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 07:11:28 2027 GMT
  host: api.lotsnotes.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LotsNotes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LotsNotes, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: LotsNotes
provider_slug: lotsnotes-com
slug: lotsnotes-com-domain-security
source_filename: lotsnotes-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lotsnotes.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:11:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lotsnotes.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:11:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lotsnotes.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lotsnotes-com/security/lotsnotes-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Knowledge Base
- Business Tools
- Collaboration
- Software-as-a-Service
---
