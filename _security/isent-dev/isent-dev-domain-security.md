---
api_specs:
- filename: isent-dev-openapi-generated.yml
  format: yaml
  label: Isent API
  slug: isent-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isent-dev/openapi/_ae-authored/isent-dev-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: isent.dev
  spf: false
hosts:
- cert_expires: Mar  5 03:00:42 2027 GMT
  host: isent.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Isent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Isent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Isent
provider_slug: isent-dev
slug: isent-dev-domain-security
source_filename: isent-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: isent.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 03:00:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: isent.dev\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/isent-dev/security/isent-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Transactional
- Marketing
- Developers
---
