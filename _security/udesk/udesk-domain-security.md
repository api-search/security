---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: udesk.cn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: www.udesk.cn
  https: false
  https_record:
    present: false
- cert_expires: Jun 26 23:59:59 2027 GMT
  host: demo.udesk.cn
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 23:59:59 2027 GMT
  host: km.udesk.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Udesk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Udesk, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Udesk
provider_slug: udesk
slug: udesk-domain-security
source_filename: udesk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.udesk.cn\n  https_record:\n    present: false\n  https: false\n- host: demo.udesk.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 23:59:59 2027 GMT\n  hsts: null\n- host: km.udesk.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: udesk.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/udesk/security/udesk-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Enterprise
- Customer Service
- Call Center
- Ticketing
- Chatbots
- CRM
- Knowledge Management
- Software-as-a-Service
- China
---
