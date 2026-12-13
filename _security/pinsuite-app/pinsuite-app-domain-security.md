---
api_specs:
- filename: pinsuite-app-openapi-generated.yml
  format: yaml
  label: PinSuite API
  slug: pinsuite-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinsuite-app/openapi/_ae-authored/pinsuite-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pinsuite.app
  spf: true
hosts:
- cert_expires: Jan  6 16:29:56 2027 GMT
  host: pinsuite.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PinSuite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PinSuite, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PinSuite
provider_slug: pinsuite-app
slug: pinsuite-app-domain-security
source_filename: pinsuite-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinsuite.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 16:29:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pinsuite.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinsuite-app/security/pinsuite-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Personal Library
- Content Saving
- Social Media
- No Ads
- Open Source
---
