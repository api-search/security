---
api_specs:
- filename: zeeg-me-api-openapi.yml
  format: yaml
  label: Zeeg Public API API
  slug: zeeg-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeeg-me/openapi/_original/zeeg-me-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: zeeg.me
  spf: true
hosts:
- cert_expires: Feb 16 08:45:53 2027 GMT
  host: zeeg.me
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zeeg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zeeg, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Zeeg
provider_slug: zeeg-me
slug: zeeg-me-domain-security
source_filename: zeeg-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zeeg.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:45:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zeeg.me\n  dnssec: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeeg-me/security/zeeg-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Phone
- Scheduling
- Automation
- CRM
---
