---
api_specs:
- filename: cofide-openapi-generated.yml
  format: yaml
  label: Cofide API
  slug: cofide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cofide/openapi/_ae-authored/cofide-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: cofide.io
  spf: true
hosts:
- cert_expires: Jan 20 01:57:19 2027 GMT
  host: cofide.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cofide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cofide, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cofide
provider_slug: cofide
slug: cofide-domain-security
source_filename: cofide-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cofide.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 01:57:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cofide.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cofide/security/cofide-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Identity
- Security
- Cloud
- Artificial Intelligence
- Workload
---
