---
api_specs:
- filename: vitef-com-b2b-v1-api-openapi.yml
  format: yaml
  label: Vitef B2B (v1) API
  slug: vitef-com-b2b-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitef-com/openapi/vitef-com-b2b-v1-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:contact@thelastcommit.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: vitef.com
  spf: true
hosts:
- cert_expires: Feb 23 02:58:03 2027 GMT
  host: vitef.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vitef Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vitef, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vitef
provider_slug: vitef-com
slug: vitef-com-domain-security
source_filename: vitef-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vitef.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:58:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vitef.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:contact@thelastcommit.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vitef-com/security/vitef-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
