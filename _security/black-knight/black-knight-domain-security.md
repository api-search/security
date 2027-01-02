---
api_specs:
- filename: Encompass_Developer_Connect_postman_collection.json
  format: json
  label: Encompass Developer Connect (sibling product under ICE)
  slug: encompass-developer-connect
  spec_type: Postman
  url: https://help.icemortgagetechnology.com/documentation/developer-connect/postman/Encompass_Developer_Connect_postman_collection.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ice.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - miro
  - openai
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: icemortgagetechnology.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: mortgagetech.ice.com
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 10:13:34 2027 GMT
  host: developer.ice.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 21:15:14 2027 GMT
  host: developer.icemortgagetechnology.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Black Knight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Black Knight, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Black Knight
provider_slug: black-knight
slug: black-knight-domain-security
source_filename: black-knight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mortgagetech.ice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: developer.ice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 10:13:34 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developer.icemortgagetechnology.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:15:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ice.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - miro\n  - openai\n\
  \  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: icemortgagetechnology.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/black-knight/security/black-knight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Mortgage
- Loan Servicing
- Loan Origination
- Secondary Marketing
- Default Management
- Investor Reporting
- Product Pricing Engine
- Real Estate Data
- Fintech
- Acquired Company
- ICE Mortgage Technology
---
