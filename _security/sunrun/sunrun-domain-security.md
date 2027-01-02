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
  domain: sunrun.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: www.sunrun.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.sunrun.com
  https: false
  https_record:
    present: false
- host: api.sunrun.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sunrun Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sunrun, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sunrun
provider_slug: sunrun
slug: sunrun-domain-security
source_filename: sunrun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sunrun.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: false\n- host: developer.sunrun.com\n  https_record:\n    present: false\n  https: false\n- host: api.sunrun.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sunrun.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sunrun/security/sunrun-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Residential Solar
- Clean Energy
---
