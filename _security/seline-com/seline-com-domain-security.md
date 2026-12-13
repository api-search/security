---
api_specs:
- filename: seline-com-openapi-generated.yml
  format: yaml
  label: Seline Analytics API
  slug: seline-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seline-com/openapi/_ae-authored/seline-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: seline.com
  spf: true
hosts:
- cert_expires: Feb 15 07:08:53 2027 GMT
  host: seline.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Seline Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seline Analytics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Seline Analytics
provider_slug: seline-com
slug: seline-com-domain-security
source_filename: seline-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seline.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:08:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: seline.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seline-com/security/seline-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Analytics
- Web
- Privacy
- Software-as-a-Service
---
