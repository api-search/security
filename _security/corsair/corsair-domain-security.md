---
api_specs:
- filename: corsair-openapi-generated.yml
  format: yaml
  label: Corsair API
  slug: corsair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corsair/openapi/_ae-authored/corsair-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: corsair.dev
  spf: true
hosts:
- cert_expires: Jan 24 19:50:14 2027 GMT
  host: www.corsair.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Corsair Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Corsair, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Corsair
provider_slug: corsair
slug: corsair-domain-security
source_filename: corsair-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.corsair.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:50:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: corsair.dev\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corsair/security/corsair-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Integration
- Platform
- MCP
---
