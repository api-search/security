---
api_specs:
- filename: surepoint-openapi-generated.yml
  format: yaml
  label: SurePoint Pro API
  slug: surepoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surepoint/openapi/_ae-authored/surepoint-openapi-generated.yml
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
  domain: surepoint.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - stripe
hosts:
- cert_expires: Feb 22 21:25:32 2027 GMT
  host: surepoint.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 11:00:28 2027 GMT
  host: api.surepoint.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SurePoint Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SurePoint Pro, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SurePoint Pro
provider_slug: surepoint
slug: surepoint-domain-security
source_filename: surepoint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: surepoint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 21:25:32 2027 GMT\n  hsts: false\n- host: api.surepoint.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 11:00:28 2027 GMT\n  hsts: false\ndomains:\n- domain: surepoint.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/surepoint/security/surepoint-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Technology
- Software
- Platform
- Services
---
