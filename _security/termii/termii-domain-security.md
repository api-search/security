---
api_specs:
- filename: termii-campaigns-api-openapi.yml
  format: yaml
  label: Termii Campaigns API
  slug: termii-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/termii/openapi/termii-campaigns-api-openapi.yml
- filename: termii-contacts-api-openapi.yml
  format: yaml
  label: Termii Contacts API
  slug: termii-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/termii/openapi/termii-contacts-api-openapi.yml
- filename: termii-insights-api-openapi.yml
  format: yaml
  label: Termii Insights API
  slug: termii-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/termii/openapi/termii-insights-api-openapi.yml
- filename: termii-messaging-api-openapi.yml
  format: yaml
  label: Termii Messaging API
  slug: termii-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/termii/openapi/termii-messaging-api-openapi.yml
- filename: termii-sender-ids-api-openapi.yml
  format: yaml
  label: Termii Sender IDs API
  slug: termii-sender-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/termii/openapi/termii-sender-ids-api-openapi.yml
- filename: termii-token-api-openapi.yml
  format: yaml
  label: Termii Token API
  slug: termii-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/termii/openapi/termii-token-api-openapi.yml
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
  domain: termii.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 26 21:21:11 2027 GMT
  host: termii.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 06:57:16 2027 GMT
  host: developers.termii.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 02:05:37 2027 GMT
  host: api.ng.termii.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Termii Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Termii, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Termii
provider_slug: termii
slug: termii-domain-security
source_filename: termii-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: termii.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 21:21:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.termii.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 06:57:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ng.termii.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 02:05:37 2027 GMT\n  hsts: null\ndomains:\n- domain: termii.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/termii/security/termii-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- SMS
- OTP
- WhatsApp
- Verification
---
