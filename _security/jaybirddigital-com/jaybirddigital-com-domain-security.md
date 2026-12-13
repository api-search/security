---
api_specs:
- filename: jaybirddigital-com-start-api-openapi.yml
  format: yaml
  label: Jaybird Digital Start API
  slug: jaybirddigital-com-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaybirddigital-com/openapi/jaybirddigital-com-start-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: jaybirddigital.com
  spf: true
hosts:
- cert_expires: Feb 12 21:51:39 2027 GMT
  host: jaybirddigital.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jaybird Digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jaybird Digital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Jaybird Digital
provider_slug: jaybirddigital-com
slug: jaybirddigital-com-domain-security
source_filename: jaybirddigital-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jaybirddigital.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:51:39 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: jaybirddigital.com\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jaybirddigital-com/security/jaybirddigital-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Software-as-a-Service
- Website Builder
- Small Business
- Low Cost
---
