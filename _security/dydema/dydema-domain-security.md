---
api_specs:
- filename: dydema-openapi-generated.yml
  format: yaml
  label: Dydema API
  slug: dydema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dydema/openapi/_ae-authored/dydema-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: dydema.com
  spf: true
hosts:
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: dydema.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dydema Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dydema, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dydema
provider_slug: dydema
slug: dydema-domain-security
source_filename: dydema-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dydema.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dydema.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dydema/security/dydema-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Brain-Computer Interface
- Neural Technology
- Startups
- Y Combinator
---
