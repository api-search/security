---
api_specs:
- filename: authsignal-actions-api-openapi.yml
  format: yaml
  label: Authsignal Actions API
  slug: authsignal-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authsignal/openapi/authsignal-actions-api-openapi.yml
- filename: authsignal-authenticators-api-openapi.yml
  format: yaml
  label: Authsignal Authenticators API
  slug: authsignal-authenticators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authsignal/openapi/authsignal-authenticators-api-openapi.yml
- filename: authsignal-challenges-api-openapi.yml
  format: yaml
  label: Authsignal Challenges API
  slug: authsignal-challenges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authsignal/openapi/authsignal-challenges-api-openapi.yml
- filename: authsignal-devices-api-openapi.yml
  format: yaml
  label: Authsignal Devices API
  slug: authsignal-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authsignal/openapi/authsignal-devices-api-openapi.yml
- filename: authsignal-sessions-api-openapi.yml
  format: yaml
  label: Authsignal Sessions API
  slug: authsignal-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authsignal/openapi/authsignal-sessions-api-openapi.yml
- filename: authsignal-users-api-openapi.yml
  format: yaml
  label: Authsignal Users API
  slug: authsignal-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authsignal/openapi/authsignal-users-api-openapi.yml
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
  domain: authsignal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May 10 23:59:59 2027 GMT
  host: www.authsignal.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:08:54 2027 GMT
  host: docs.authsignal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  1 10:06:20 2027 GMT
  host: api.authsignal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Authsignal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Authsignal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Authsignal
provider_slug: authsignal
slug: authsignal-domain-security
source_filename: authsignal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.authsignal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: docs.authsignal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:08:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.authsignal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 10:06:20 2027 GMT\n  hsts: null\ndomains:\n- domain: authsignal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/authsignal/security/authsignal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Passkeys
- MFA
- Step-Up
- Passwordless
- Risk Management
- Biometrics
- Identity Verification
---
