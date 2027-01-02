---
api_specs:
- filename: attest-studies-api-openapi.yml
  format: yaml
  label: Attest Studies API
  slug: attest-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attest/openapi/attest-studies-api-openapi.yml
- filename: attest-study-api-openapi.yml
  format: yaml
  label: Attest Study API
  slug: attest-study-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attest/openapi/attest-study-api-openapi.yml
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
  domain: askattest.com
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
  - openai
hosts:
- cert_expires: Feb 10 00:57:40 2027 GMT
  host: www.askattest.com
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
- cert_expires: Jan 24 11:40:16 2027 GMT
  host: developers.askattest.com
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
- cert_expires: Jul  3 13:37:38 2027 GMT
  host: api.askattest.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Attest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Attest, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Attest
provider_slug: attest
slug: attest-domain-security
source_filename: attest-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.askattest.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:57:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.askattest.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:40:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.askattest.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 13:37:38 2027 GMT\n  hsts: null\ndomains:\n- domain: askattest.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n\
  \  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/attest/security/attest-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Consumer Insights
- Market Research
- Consumer
- Analytics
---
