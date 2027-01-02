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
  dnssec: false
  dnssec_validated: false
  domain: huronconsultinggroup.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 13 21:08:58 2027 GMT
  host: www.huronconsultinggroup.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.huronconsultinggroup.com
  https: false
  https_record:
    present: false
- host: api.huronconsultinggroup.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Huron Consulting Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Huron Consulting Group, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Huron Consulting Group
provider_slug: huron-consulting-group
slug: huron-consulting-group-domain-security
source_filename: huron-consulting-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.huronconsultinggroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:08:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.huronconsultinggroup.com\n  https_record:\n    present: false\n  https: false\n- host: api.huronconsultinggroup.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: huronconsultinggroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/huron-consulting-group/security/huron-consulting-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Consulting
- Healthcare
- Education
---
