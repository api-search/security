---
api_specs:
- filename: sessions
  format: yaml
  label: SessionStack REST API
  slug: sessionstack-api
  spec_type: OpenAPI
  url: https://docs.sessionstack.com/reference/sessions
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
  dnssec_validated: false
  domain: sessionstack.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- host: www.sessionstack.com
  https: false
  https_record:
    present: false
- cert_expires: Jan 29 13:21:32 2027 GMT
  host: docs.sessionstack.com
  hsts: null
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
- host: api.sessionstack.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SessionStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SessionStack, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SessionStack
provider_slug: sessionstack
slug: sessionstack-domain-security
source_filename: sessionstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sessionstack.com\n  https_record:\n    present: false\n  https: false\n- host: docs.sessionstack.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:21:32 2027 GMT\n  hsts: null\n- host: api.sessionstack.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sessionstack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sessionstack/security/sessionstack-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Session Replay
- User Monitoring
- Digital Experience Analytics
- Session Recording
- Co-Browsing
- Error Tracking
- Support Workflows
- User Behavior Analytics
---
