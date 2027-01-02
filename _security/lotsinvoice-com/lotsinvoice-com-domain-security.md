---
api_specs:
- filename: lotsinvoice-com-openapi.yml
  format: yaml
  label: LotsInvoice API
  slug: lotsinvoice-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotsinvoice-com/openapi/lotsinvoice-com-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: lotsinvoice.com
  spf: false
hosts:
- cert_expires: Mar  7 09:00:50 2027 GMT
  host: lotsinvoice.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 09:00:50 2027 GMT
  host: api.lotsinvoice.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LotsInvoice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LotsInvoice, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: LotsInvoice
provider_slug: lotsinvoice-com
slug: lotsinvoice-com-domain-security
source_filename: lotsinvoice-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lotsinvoice.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:00:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lotsinvoice.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:00:50 2027 GMT\n  hsts: false\ndomains:\n- domain: lotsinvoice.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lotsinvoice-com/security/lotsinvoice-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Invoicing
- Software-as-a-Service
- Small Business
- Freelancers
- Cloud
---
