---
api_specs:
- filename: pattern-group-openapi-generated.yml
  format: yaml
  label: Pattern API
  slug: pattern-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pattern-group/openapi/_ae-authored/pattern-group-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: pattern.com
  spf: true
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: pattern.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pattern Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pattern, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pattern
provider_slug: pattern-group
slug: pattern-group-domain-security
source_filename: pattern-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pattern.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pattern.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pattern-group/security/pattern-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Platform
- Acceleration
- Marketplace
- Social Commerce
- Company
---
