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
  domain: tempus.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Feb 21 11:47:03 2027 GMT
  host: www.tempus.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tempus AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tempus AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tempus AI
provider_slug: tempus-ai
slug: tempus-ai-domain-security
source_filename: tempus-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tempus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 11:47:03 2027 GMT\n  hsts: null\ndomains:\n- domain: tempus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tempus-ai/security/tempus-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Precision Medicine
- Genomics
- Healthcare
- Molecular Diagnostics
- Oncology
- Real-World Data
- Artificial Intelligence
- Diagnostics
---
