---
api_specs:
- filename: green-api-com-openapi-generated.yml
  format: yaml
  label: green-api-com API
  slug: green-api-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-api-com/openapi/_ae-authored/green-api-com-openapi-generated.yml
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
  domain: green-api.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - postman
hosts:
- cert_expires: Jan 10 05:14:17 2027 GMT
  host: green-api.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 19:17:02 2027 GMT
  host: api.green-api.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: green-api-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for green-api-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: green-api-com
provider_slug: green-api-com
slug: green-api-com-domain-security
source_filename: green-api-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: green-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 05:14:17 2027 GMT\n  hsts: false\n- host: api.green-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 19:17:02 2027 GMT\n  hsts: null\ndomains:\n- domain: green-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/green-api-com/security/green-api-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Messaging
- WhatsApp
- Integration
---
