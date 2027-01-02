---
api_specs:
- filename: fylamynt-openapi-generated.yml
  format: yaml
  label: Fylamynt API
  slug: fylamynt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fylamynt/openapi/_ae-authored/fylamynt-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: fylamynt.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: solarwinds.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - miro
  - stripe
hosts:
- host: www.fylamynt.com
  https: false
  https_record:
    present: false
- host: docs.fylamynt.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 10 13:16:25 2027 GMT
  host: support.incidents.cloud.solarwinds.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fylamynt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fylamynt, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fylamynt
provider_slug: fylamynt
slug: fylamynt-domain-security
source_filename: fylamynt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fylamynt.com\n  https_record:\n    present: false\n  https: false\n- host: docs.fylamynt.com\n  https_record:\n    present: false\n  https: false\n- host: support.incidents.cloud.solarwinds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:16:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fylamynt.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: solarwinds.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n\
  \  - docusign\n  - facebook\n  - google\n  - miro\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fylamynt/security/fylamynt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cloud
- Automation
- Incident Response
- Orchestration
- Platform
---
