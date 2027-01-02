---
api_specs:
- filename: credorax-charges-api-openapi.yml
  format: yaml
  label: Credorax Charges API
  slug: credorax-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credorax/openapi/credorax-charges-api-openapi.yml
- filename: credorax-customers-api-openapi.yml
  format: yaml
  label: Credorax Customers API
  slug: credorax-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credorax/openapi/credorax-customers-api-openapi.yml
- filename: credorax-events-api-openapi.yml
  format: yaml
  label: Credorax Events API
  slug: credorax-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credorax/openapi/credorax-events-api-openapi.yml
- filename: credorax-plans-api-openapi.yml
  format: yaml
  label: Credorax Plans API
  slug: credorax-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credorax/openapi/credorax-plans-api-openapi.yml
- filename: credorax-tokens-api-openapi.yml
  format: yaml
  label: Credorax Tokens API
  slug: credorax-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credorax/openapi/credorax-tokens-api-openapi.yml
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
  domain: shift4.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Jan 27 13:44:41 2027 GMT
  host: www.shift4.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 13:17:18 2027 GMT
  host: dev.shift4.com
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
- cert_expires: Feb 17 04:47:28 2027 GMT
  host: api.shift4.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Credorax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Credorax, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Credorax
provider_slug: credorax
slug: credorax-domain-security
source_filename: credorax-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shift4.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:44:41 2027 GMT\n  hsts: null\n- host: dev.shift4.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 13:17:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.shift4.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 04:47:28 2027 GMT\n  hsts: null\ndomains:\n- domain: shift4.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/credorax/security/credorax-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
