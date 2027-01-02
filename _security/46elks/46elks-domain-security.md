---
api_specs:
- filename: 46elks-mms-api-openapi.yml
  format: yaml
  label: 46elks MMS API
  slug: 46elks-mms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-mms-api-openapi.yml
- filename: 46elks-numbers-api-openapi.yml
  format: yaml
  label: 46elks Numbers API
  slug: 46elks-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-numbers-api-openapi.yml
- filename: 46elks-sms-api-openapi.yml
  format: yaml
  label: 46elks SMS API
  slug: 46elks-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-sms-api-openapi.yml
- filename: 46elks-account-api-openapi.yml
  format: yaml
  label: 46elks AB Account API
  slug: 46elks-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-account-api-openapi.yml
- filename: 46elks-calls-api-openapi.yml
  format: yaml
  label: 46elks AB Calls API
  slug: 46elks-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-calls-api-openapi.yml
- filename: 46elks-media-api-openapi.yml
  format: yaml
  label: 46elks AB Media API
  slug: 46elks-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-media-api-openapi.yml
- filename: 46elks-sub-account-api-openapi.yml
  format: yaml
  label: 46elks AB Sub Account API
  slug: 46elks-sub-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/46elks/openapi/46elks-sub-account-api-openapi.yml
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
  domain: 46elks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  3 13:38:49 2027 GMT
  host: 46elks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 13:38:49 2027 GMT
  host: api.46elks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 46elks AB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 46elks AB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 46elks AB
provider_slug: 46elks
slug: 46elks-domain-security
source_filename: 46elks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 46elks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 13:38:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.46elks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  3 13:38:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 46elks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/46elks/security/46elks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CPaaS
- SMS
- MMS
- Voice
- Messaging
- Phone Numbers
- Communications
- Sweden
---
