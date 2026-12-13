---
api_specs:
- filename: obituarymonitor-verify-api-openapi.yml
  format: yaml
  label: ObituaryMonitor Verify API
  slug: obituarymonitor-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obituarymonitor/openapi/obituarymonitor-verify-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: obituarymonitor.com
  spf: true
hosts:
- cert_expires: Jan 26 16:53:49 2027 GMT
  host: obituarymonitor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  9 07:17:57 2027 GMT
  host: api.obituarymonitor.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ObituaryMonitor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ObituaryMonitor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ObituaryMonitor
provider_slug: obituarymonitor
slug: obituarymonitor-domain-security
source_filename: obituarymonitor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: obituarymonitor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:53:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.obituarymonitor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 07:17:57 2027 GMT\n  hsts: null\ndomains:\n- domain: obituarymonitor.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obituarymonitor/security/obituarymonitor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Death Verification
- Legal Tech
- Data
---
