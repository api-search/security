---
api_specs:
- filename: schedulala-com-openapi-generated.yml
  format: yaml
  label: Schedulala API
  slug: schedulala-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulala-com/openapi/_ae-authored/schedulala-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: schedulala.com
  spf: true
hosts:
- cert_expires: Feb  1 00:53:04 2027 GMT
  host: schedulala.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Schedulala Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schedulala, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Schedulala
provider_slug: schedulala-com
slug: schedulala-com-domain-security
source_filename: schedulala-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schedulala.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 00:53:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: schedulala.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schedulala-com/security/schedulala-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Scheduling
- Marketing
- Automation
---
