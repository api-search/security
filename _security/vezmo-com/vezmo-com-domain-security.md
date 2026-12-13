---
api_specs:
- filename: vezmo-com-openapi-generated.yml
  format: yaml
  label: Vezmo API
  slug: vezmo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vezmo-com/openapi/_ae-authored/vezmo-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: vezmo.com
  spf: true
hosts:
- cert_expires: Feb  3 14:01:09 2027 GMT
  host: vezmo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vezmo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vezmo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vezmo
provider_slug: vezmo-com
slug: vezmo-com-domain-security
source_filename: vezmo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vezmo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:01:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vezmo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vezmo-com/security/vezmo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Banking
- Cards
---
