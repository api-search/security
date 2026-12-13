---
api_specs:
- filename: enmacc-openapi-generated.yml
  format: yaml
  label: Enmacc API
  slug: enmacc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enmacc/openapi/_ae-authored/enmacc-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: enmacc.com
  spf: true
hosts:
- cert_expires: Jan 28 11:11:06 2027 GMT
  host: enmacc.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Enmacc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enmacc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Enmacc
provider_slug: enmacc
slug: enmacc-domain-security
source_filename: enmacc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: enmacc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:11:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: enmacc.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enmacc/security/enmacc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- Trading
- OTC
- Platform
---
