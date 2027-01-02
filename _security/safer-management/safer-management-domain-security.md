---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: safermgmt.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - microsoft
hosts:
- host: www.safermgmt.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Safer Management Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Safer Management, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Safer Management
provider_slug: safer-management
slug: safer-management-domain-security
source_filename: safer-management-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.safermgmt.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: safermgmt.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/safer-management/security/safer-management-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Education
- K-12
- Attendance Tracking
- Student Information
- Y Combinator
---
