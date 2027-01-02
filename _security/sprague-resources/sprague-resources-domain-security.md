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
  domain: spragueenergy.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 28 21:26:34 2027 GMT
  host: www.spragueenergy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sprague Resources Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sprague Resources, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sprague Resources
provider_slug: sprague-resources
slug: sprague-resources-domain-security
source_filename: sprague-resources-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spragueenergy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 28 21:26:34 2027 GMT\n  hsts: false\ndomains:\n- domain: spragueenergy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sprague-resources/security/sprague-resources-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Energy
- Petroleum
- Natural Gas
- Fuel Distribution
- Materials Handling
- Northeast
---
