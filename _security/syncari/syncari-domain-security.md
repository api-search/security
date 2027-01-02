---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: syncari.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Feb 15 16:25:45 2027 GMT
  host: syncari.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 07:47:15 2027 GMT
  host: support.syncari.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 22:06:01 2027 GMT
  host: api.syncari.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Syncari Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Syncari, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Syncari
provider_slug: syncari
slug: syncari-domain-security
source_filename: syncari-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: syncari.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:25:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.syncari.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 07:47:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.syncari.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 22:06:01 2027 GMT\n  hsts: null\ndomains:\n- domain: syncari.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/syncari/security/syncari-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Master Data Management
- Data Unification
- Data Integration
- iPaaS
- Data Quality
- Data Governance
- Embedded Integration
- MCP
- Agent-Native
- Revenue Operations
- Data Synchronization
---
