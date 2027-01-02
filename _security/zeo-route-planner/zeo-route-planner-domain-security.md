---
api_specs:
- filename: zeo-route-planner-openapi-generated.yml
  format: yaml
  label: Zeo Route Planner API
  slug: zeo-route-planner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeo-route-planner/openapi/_ae-authored/zeo-route-planner-openapi-generated.yml
- filename: zeo-route-planner-plugin-openapi.yaml
  format: yaml
  label: Zeo Route Planner Plugin API
  slug: zeo-route-planner-plugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeo-route-planner/openapi/_original/zeo-route-planner-plugin-openapi.yaml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zeorouteplanner.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Mar 18 06:19:35 2027 GMT
  host: zeorouteplanner.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zeo Route Planner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zeo Route Planner, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zeo Route Planner
provider_slug: zeo-route-planner
slug: zeo-route-planner-domain-security
source_filename: zeo-route-planner-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zeorouteplanner.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 06:19:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zeorouteplanner.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeo-route-planner/security/zeo-route-planner-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Route Optimization
- Logistics
- Last Mile Delivery
- Fleet Management
- Delivery
- Webhook
---
