---
api_specs:
- filename: dazie-io-account-api-openapi.yml
  format: yaml
  label: dazie Account API
  slug: dazie-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dazie-io/openapi/dazie-io-account-api-openapi.yml
- filename: dazie-io-calls-api-openapi.yml
  format: yaml
  label: dazie Calls API
  slug: dazie-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dazie-io/openapi/dazie-io-calls-api-openapi.yml
- filename: dazie-io-journal-api-openapi.yml
  format: yaml
  label: dazie Journal API
  slug: dazie-io-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dazie-io/openapi/dazie-io-journal-api-openapi.yml
- filename: dazie-io-memories-api-openapi.yml
  format: yaml
  label: dazie Memories API
  slug: dazie-io-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dazie-io/openapi/dazie-io-memories-api-openapi.yml
- filename: dazie-io-to-dos-api-openapi.yml
  format: yaml
  label: dazie To Dos API
  slug: dazie-io-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dazie-io/openapi/dazie-io-to-dos-api-openapi.yml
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
  domain: dazie.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 00:46:39 2027 GMT
  host: www.dazie.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 18:33:36 2027 GMT
  host: docs.dazie.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 14:34:52 2027 GMT
  host: api.dazie.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: dazie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dazie, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: dazie
provider_slug: dazie-io
slug: dazie-io-domain-security
source_filename: dazie-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dazie.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:46:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.dazie.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:33:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dazie.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 14:34:52 2027 GMT\n  hsts: null\ndomains:\n- domain: dazie.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dazie-io/security/dazie-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Voice
- Journaling
- Artificial Intelligence
- Productivity
- Early Access
---
