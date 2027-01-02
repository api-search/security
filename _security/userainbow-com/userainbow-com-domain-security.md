---
api_specs:
- filename: userainbow-com-agency-api-openapi.yml
  format: yaml
  label: Rainbow Agency API
  slug: userainbow-com-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userainbow-com/openapi/userainbow-com-agency-api-openapi.yml
- filename: userainbow-com-appetite-api-openapi.yml
  format: yaml
  label: Rainbow Appetite API
  slug: userainbow-com-appetite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userainbow-com/openapi/userainbow-com-appetite-api-openapi.yml
- filename: userainbow-com-indication-api-openapi.yml
  format: yaml
  label: Rainbow Indication API
  slug: userainbow-com-indication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userainbow-com/openapi/userainbow-com-indication-api-openapi.yml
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
  domain: userainbow.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  9 21:26:51 2027 GMT
  host: userainbow.com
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
- cert_expires: May 15 23:59:59 2027 GMT
  host: api.demo.userainbow.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rainbow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rainbow, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rainbow
provider_slug: userainbow-com
slug: userainbow-com-domain-security
source_filename: userainbow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: userainbow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:26:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.demo.userainbow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: userainbow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/userainbow-com/security/userainbow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Restaurant
- Commercial Real Estate
- Beauty and Wellness
- Agents
- MGA
---
