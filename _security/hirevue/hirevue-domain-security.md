---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hirevue.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 26 05:59:38 2027 GMT
  host: www.hirevue.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.hirevue.com
  https: false
  https_record:
    present: false
- host: api.hirevue.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HireVue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HireVue, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: HireVue
provider_slug: hirevue
slug: hirevue-domain-security
source_filename: hirevue-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hirevue.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:59:38 2027 GMT\n  hsts: false\n- host: developer.hirevue.com\n  https_record:\n    present: false\n  https: false\n- host: api.hirevue.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: hirevue.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hirevue/security/hirevue-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Video Interviewing
- Assessment
- AI Hiring
- Scheduling
- Conversational AI
- Human Resources
- Recruiting
---
