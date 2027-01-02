---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blueowl.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Jan 20 15:11:36 2027 GMT
  host: www.blueowl.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blue Owl Capital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blue Owl Capital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Blue Owl Capital
provider_slug: blue-owl-capital
slug: blue-owl-capital-domain-security
source_filename: blue-owl-capital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blueowl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:11:36 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: blueowl.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blue-owl-capital/security/blue-owl-capital-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Alternative Asset Management
- Private Credit
- Real Assets
- GP Strategic Capital
- Direct Lending
- Net Lease Real Estate
- Insurance Solutions
- Asset Management
- Financial Services
---
