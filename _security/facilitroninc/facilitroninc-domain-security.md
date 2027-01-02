---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: facilitron.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 02:36:30 2027 GMT
  host: www.facilitron.com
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
name: Facilitron Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Facilitron, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Facilitron
provider_slug: facilitroninc
slug: facilitroninc-domain-security
source_filename: facilitroninc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.facilitron.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 02:36:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: facilitron.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/facilitroninc/security/facilitroninc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Technology
- Platform
- Services
- Facility Management
- Scheduling
- Work Order Automation
- CMMS
- Building Automation
- Inspection Tool
- Developer Fees
- Event Ticketing
---
