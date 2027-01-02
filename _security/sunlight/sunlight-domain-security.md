---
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
  domain: sunlight.is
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
- host: sunlight.is
  https: false
  https_record:
    present: false
- cert_expires: Jan 28 14:45:19 2027 GMT
  host: docs.sunlight.is
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.sunlight.is
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sunlight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sunlight, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sunlight
provider_slug: sunlight
slug: sunlight-domain-security
source_filename: sunlight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sunlight.is\n  https_record:\n    present: false\n  https: false\n- host: docs.sunlight.is\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:45:19 2027 GMT\n  hsts: false\n- host: app.sunlight.is\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sunlight.is\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sunlight/security/sunlight-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Education
- EdTech
- Learning
- Budgeting
- Spending
- Fintech
- JSON:API
- Group
- Order
---
