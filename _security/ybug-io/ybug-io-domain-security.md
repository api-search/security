---
api_specs:
- filename: ybug-io-openapi-generated.yml
  format: yaml
  label: Ybug API
  slug: ybug-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ybug-io/openapi/_ae-authored/ybug-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: ybug.io
  spf: true
hosts:
- cert_expires: Jan 19 19:12:53 2027 GMT
  host: ybug.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ybug Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ybug, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ybug
provider_slug: ybug-io
slug: ybug-io-domain-security
source_filename: ybug-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ybug.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:12:53 2027 GMT\n  hsts: false\ndomains:\n- domain: ybug.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ybug-io/security/ybug-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Visual Bug Reporting
- Feedback Tool
- Web Integration
- Software-as-a-Service
- Customer Service
---
