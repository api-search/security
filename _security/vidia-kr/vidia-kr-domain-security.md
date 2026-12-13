---
api_specs:
- filename: vidia-kr-openapi-generated.yml
  format: yaml
  label: VIDIA API
  slug: vidia-kr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidia-kr/openapi/_ae-authored/vidia-kr-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vidia.kr
  spf: false
hosts:
- cert_expires: Feb 18 08:32:31 2027 GMT
  host: vidia.kr
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VIDIA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VIDIA, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: VIDIA
provider_slug: vidia-kr
slug: vidia-kr-domain-security
source_filename: vidia-kr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vidia.kr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 08:32:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vidia.kr\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vidia-kr/security/vidia-kr-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Video
- Platform
- Software-as-a-Service
---
