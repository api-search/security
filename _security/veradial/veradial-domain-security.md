---
api_specs:
- filename: veradial-hooks-api-openapi.yml
  format: yaml
  label: VeraDial Hooks API
  slug: veradial-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-hooks-api-openapi.yml
- filename: veradial-keys-api-openapi.yml
  format: yaml
  label: VeraDial Keys API
  slug: veradial-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-keys-api-openapi.yml
- filename: veradial-lines-api-openapi.yml
  format: yaml
  label: VeraDial Lines API
  slug: veradial-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-lines-api-openapi.yml
- filename: veradial-me-api-openapi.yml
  format: yaml
  label: VeraDial Me API
  slug: veradial-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-me-api-openapi.yml
- filename: veradial-samples-api-openapi.yml
  format: yaml
  label: VeraDial Samples API
  slug: veradial-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-samples-api-openapi.yml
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
  domain: veradial.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 23:53:10 2027 GMT
  host: veradial.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 10:12:19 2027 GMT
  host: api.veradial.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VeraDial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VeraDial, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VeraDial
provider_slug: veradial
slug: veradial-domain-security
source_filename: veradial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veradial.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:53:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.veradial.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 10:12:19 2027 GMT\n  hsts: false\ndomains:\n- domain: veradial.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veradial/security/veradial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Receptionist
- Business Phone
- Telephony
- Voice AI
- SMS
- Webhook
- MCP
- Small Business
---
