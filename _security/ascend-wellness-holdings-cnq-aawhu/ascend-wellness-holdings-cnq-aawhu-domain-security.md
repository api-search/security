---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: awholdings.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - microsoft
hosts:
- cert_expires: Mar  2 09:14:07 2027 GMT
  host: awholdings.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ascend Wellness Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ascend Wellness Holdings, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ascend Wellness Holdings
provider_slug: ascend-wellness-holdings-cnq-aawhu
slug: ascend-wellness-holdings-cnq-aawhu-domain-security
source_filename: ascend-wellness-holdings-cnq-aawhu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: awholdings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 09:14:07 2027 GMT\n  hsts: false\ndomains:\n- domain: awholdings.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ascend-wellness-holdings-cnq-aawhu/security/ascend-wellness-holdings-cnq-aawhu-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cannabis
- Retail
- Dispensaries
- Cultivation
- Consumer Products
- Healthcare
---
