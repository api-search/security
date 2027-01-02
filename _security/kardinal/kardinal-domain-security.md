---
api_specs:
- filename: kardinal-plan-api-openapi.yml
  format: yaml
  label: Kardinal Plan API
  slug: kardinal-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kardinal/openapi/kardinal-plan-api-openapi.yml
- filename: kardinal-solution-api-openapi.yml
  format: yaml
  label: Kardinal Solution API
  slug: kardinal-solution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kardinal/openapi/kardinal-solution-api-openapi.yml
- filename: kardinal-webhook-api-openapi.yml
  format: yaml
  label: Kardinal Webhook API
  slug: kardinal-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kardinal/openapi/kardinal-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: kardinal.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 02:13:50 2027 GMT
  host: kardinal.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 11:03:32 2027 GMT
  host: developers.kardinal.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 15:43:22 2027 GMT
  host: app.kardinal.ai
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kardinal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kardinal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kardinal
provider_slug: kardinal
slug: kardinal-domain-security
source_filename: kardinal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kardinal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 02:13:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.kardinal.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:03:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.kardinal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 15:43:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: kardinal.ai\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kardinal/security/kardinal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- Route Optimization
- Vehicle Routing
- Last Mile Delivery
- Logistics
- Supply Chain
- Transportation
- Fleet Management
- Optimization
- A2A
---
