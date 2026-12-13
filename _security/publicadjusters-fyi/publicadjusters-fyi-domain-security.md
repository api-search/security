---
api_specs:
- filename: publicadjusters-fyi-openapi-generated.yml
  format: yaml
  label: Public Adjusters Directory API
  slug: publicadjusters-fyi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicadjusters-fyi/openapi/_ae-authored/publicadjusters-fyi-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: publicadjusters.fyi
  spf: true
hosts:
- cert_expires: Jan 18 07:58:54 2027 GMT
  host: publicadjusters.fyi
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Public Adjusters Directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Public Adjusters Directory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Public Adjusters Directory
provider_slug: publicadjusters-fyi
slug: publicadjusters-fyi-domain-security
source_filename: publicadjusters-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: publicadjusters.fyi\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 07:58:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: publicadjusters.fyi\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/publicadjusters-fyi/security/publicadjusters-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Public Adjusters
- Insurance
- Claims
- Directory
- Marketplace
---
