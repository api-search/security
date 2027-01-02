---
api_specs:
- filename: notifar-io-openapi-generated.yml
  format: yaml
  label: Notifario REST API
  slug: notifar-io-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifar-io/openapi/_ae-authored/notifar-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: notifar.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 13:24:39 2027 GMT
  host: notifar.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Notifario Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Notifario, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Notifario
provider_slug: notifar-io
slug: notifar-io-domain-security
source_filename: notifar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: notifar.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:24:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: notifar.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/notifar-io/security/notifar-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Monitoring
- Uptime Monitoring
- Website Monitoring
- Server Monitoring
- SSL Monitoring
- Incidents
- Status Pages
- MCP
- Russia
---
