---
api_specs:
- filename: qbe-ctp-switch-api-openapi.yml
  format: yaml
  label: QBE Insurance CTP Switch API
  slug: qbe-ctp-switch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qbe/openapi/qbe-ctp-switch-api-openapi.yml
- filename: qbe-digital-brokers-api-openapi.yml
  format: yaml
  label: QBE Insurance Digital Brokers API
  slug: qbe-digital-brokers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qbe/openapi/qbe-digital-brokers-api-openapi.yml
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
  domain: qbe.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - miro
  - openai
hosts:
- cert_expires: Jan 23 23:59:59 2027 GMT
  host: www.qbe.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: connect.api-au.qbe.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: gateway.api-au.qbe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: QBE Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QBE Insurance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: QBE Insurance
provider_slug: qbe
slug: qbe-domain-security
source_filename: qbe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qbe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 23 23:59:59 2027 GMT\n  hsts: null\n- host: connect.api-au.qbe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gateway.api-au.qbe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: qbe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qbe/security/qbe-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Insurance
- Australia
- Property and Casualty
- Commercial Insurance
- Underwriting
- Policy Administration
- Quotes
- Reinsurance
- Carrier
- Partner API
---
