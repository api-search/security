---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: acceleon.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jul  9 19:46:16 2027 GMT
  host: acceleon.com.au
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
name: Acceleon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acceleon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Acceleon
provider_slug: acceleon-com-au
slug: acceleon-com-au-domain-security
source_filename: acceleon-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acceleon.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  9 19:46:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acceleon.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acceleon-com-au/security/acceleon-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity Verification
- Data Enrichment
- Fraud Protection
- ASIC Data
- Company Data
- KYC
- Australia
- Customer Data
---
