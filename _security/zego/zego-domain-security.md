---
api_specs:
- filename: zego-customer-integration-api-openapi.yml
  format: yaml
  label: Zego Customer Integration API
  slug: zego-customer-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zego/openapi/zego-customer-integration-api-openapi.yml
- filename: zego-customers-api-openapi.yml
  format: yaml
  label: Zego Customers API
  slug: zego-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zego/openapi/zego-customers-api-openapi.yml
- filename: zego-occupations-api-openapi.yml
  format: yaml
  label: Zego Occupations API
  slug: zego-occupations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zego/openapi/zego-occupations-api-openapi.yml
- filename: zego-policies-api-openapi.yml
  format: yaml
  label: Zego Policies API
  slug: zego-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zego/openapi/zego-policies-api-openapi.yml
- filename: zego-shifts-api-openapi.yml
  format: yaml
  label: Zego Shifts API
  slug: zego-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zego/openapi/zego-shifts-api-openapi.yml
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
  domain: zego.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Feb  9 17:43:11 2027 GMT
  host: www.zego.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: developer.zego.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 17:43:11 2027 GMT
  host: api.zego.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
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
name: Zego Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zego, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zego
provider_slug: zego
slug: zego-domain-security
source_filename: zego-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zego.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:43:11 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: developer.zego.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: false\n- host: api.zego.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:43:11 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: zego.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n \
  \ - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zego/security/zego-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Insurtech
- Auto Insurance
- Gig Economy
- Telematics
- Fleet Insurance
- Public Liability
- Partner API
---
