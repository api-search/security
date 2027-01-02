---
api_specs:
- filename: erzycall-com-openapi-generated.yml
  format: yaml
  label: ErzyCall API
  slug: erzycall-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/erzycall-com/openapi/_ae-authored/erzycall-com-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: erzycall.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 16:23:15 2027 GMT
  host: erzycall.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 19:11:24 2027 GMT
  host: app.erzycall.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ErzyCall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ErzyCall, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ErzyCall
provider_slug: erzycall-com
slug: erzycall-com-domain-security
source_filename: erzycall-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: erzycall.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 16:23:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.erzycall.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:11:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: erzycall.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/erzycall-com/security/erzycall-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Call
- Virtual Receptionist
- Inbound Calls
- Outbound Calls
- WhatsApp
- Appointment Scheduling
- CRM Integration
- Call Analytics
---
