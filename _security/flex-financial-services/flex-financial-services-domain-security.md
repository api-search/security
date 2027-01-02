---
api_specs:
- filename: flex-financial-services-openapi-generated.yml
  format: yaml
  label: Flex Financial Services API
  slug: flex-financial-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flex-financial-services/openapi/_ae-authored/flex-financial-services-openapi-generated.yml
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
  domain: flex.one
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Jan 24 20:01:38 2027 GMT
  host: www.flex.one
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
- cert_expires: Feb 21 23:36:44 2027 GMT
  host: api.flex.one
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flex Financial Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flex Financial Services, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Flex Financial Services
provider_slug: flex-financial-services
slug: flex-financial-services-domain-security
source_filename: flex-financial-services-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flex.one\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:01:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.flex.one\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:36:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flex.one\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flex-financial-services/security/flex-financial-services-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Payments
- Cash Management
- Treasury
- Financial Data Analytics
- Enterprise
---
