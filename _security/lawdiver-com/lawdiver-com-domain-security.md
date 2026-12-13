---
api_specs:
- filename: lawdiver-com-openapi.yml
  format: yaml
  label: LawDiver API
  slug: lawdiver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawdiver-com/openapi/lawdiver-com-openapi.yml
- filename: lawdiver-com-openapi-generated.yml
  format: yaml
  label: LawDiver API
  slug: lawdiver-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawdiver-com/openapi/_ae-authored/lawdiver-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@lawdiver.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: lawdiver.com
  spf: true
hosts:
- cert_expires: Feb  4 01:20:09 2027 GMT
  host: lawdiver.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LawDiver Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LawDiver, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: LawDiver
provider_slug: lawdiver-com
slug: lawdiver-com-domain-security
source_filename: lawdiver-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lawdiver.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 01:20:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lawdiver.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@lawdiver.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lawdiver-com/security/lawdiver-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Legal Tech
- Legal Research
- Free
- Case Law
- Citations
- MCP
---
