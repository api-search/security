---
api_specs:
- filename: inky-openapi-generated.yml
  format: yaml
  label: Inky API
  slug: inky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inky/openapi/_ae-authored/inky-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@inky.com"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: inky.com
  spf: true
hosts:
- cert_expires: Jan 27 02:08:46 2027 GMT
  host: www.inky.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Inky Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inky, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Inky
provider_slug: inky
slug: inky-domain-security
source_filename: inky-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inky.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 02:08:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: inky.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@inky.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inky/security/inky-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email Security
- Artificial Intelligence
- MSP
- Phishing Protection
---
