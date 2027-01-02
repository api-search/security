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
  domain: eltropy.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  9 17:18:11 2027 GMT
  host: eltropy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Eltropy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eltropy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Eltropy
provider_slug: eltropy
slug: eltropy-domain-security
source_filename: eltropy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eltropy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:18:11 2027 GMT\n  hsts: null\ndomains:\n- domain: eltropy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eltropy/security/eltropy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Credit Union
- Community Banks
- Contact Center
- Lending
- Payments
- Fraud Prevention
- Branch Operations
---
