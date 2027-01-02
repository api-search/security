---
api_specs:
- filename: action-target-net-range-info-api-openapi.yml
  format: yaml
  label: Action Target Range Info API
  slug: action-target-net-range-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/action-target-net/openapi/action-target-net-range-info-api-openapi.yml
- filename: action-target-net-sessions-api-openapi.yml
  format: yaml
  label: Action Target Sessions API
  slug: action-target-net-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/action-target-net/openapi/action-target-net-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: action-target.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 20:33:06 2027 GMT
  host: action-target.net
  hsts: true
  hsts_max_age: 315360000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Action Target Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Action Target, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Action Target
provider_slug: action-target-net
slug: action-target-net-domain-security
source_filename: action-target-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: action-target.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 15 20:33:06 2027 GMT\n  hsts: true\n  hsts_max_age: 315360000\ndomains:\n- domain: action-target.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/action-target-net/security/action-target-net-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- Shooting Ranges
- Point of Sale
- Range Management
- IoT
- Sessions
- Webhooks
- Integrations
---
