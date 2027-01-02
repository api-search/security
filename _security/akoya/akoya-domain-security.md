---
api_specs:
- filename: akoya-openapi-generated.yml
  format: yaml
  label: Akoya API
  slug: akoya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akoya/openapi/_ae-authored/akoya-openapi-generated.yml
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
  domain: akoya.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - openai
hosts:
- cert_expires: Feb  8 22:47:51 2027 GMT
  host: akoya.com
  hsts: true
  hsts_max_age: 3628800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: docs.akoya.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.akoya.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Akoya Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Akoya, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Akoya
provider_slug: akoya
slug: akoya-domain-security
source_filename: akoya-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: akoya.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 22:47:51 2027 GMT\n  hsts: true\n  hsts_max_age: 3628800\n- host: docs.akoya.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: false\n- host: api.akoya.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: akoya.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/akoya/security/akoya-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Open Banking
- Open Finance
- Aggregator
- Data Access Network
- Tokenized
- Consumer-Permissioned
- FDX
- Account Aggregation
- United States
- Data Aggregation
---
