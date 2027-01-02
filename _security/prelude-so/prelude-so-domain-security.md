---
api_specs:
- filename: prelude-so-lookup-api-openapi.yml
  format: yaml
  label: Prelude Lookup API
  slug: prelude-so-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelude-so/openapi/prelude-so-lookup-api-openapi.yml
- filename: prelude-so-transactional-api-openapi.yml
  format: yaml
  label: Prelude Transactional API
  slug: prelude-so-transactional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelude-so/openapi/prelude-so-transactional-api-openapi.yml
- filename: prelude-so-verification-api-openapi.yml
  format: yaml
  label: Prelude Verification API
  slug: prelude-so-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelude-so/openapi/prelude-so-verification-api-openapi.yml
- filename: prelude-so-watch-api-openapi.yml
  format: yaml
  label: Prelude Watch API
  slug: prelude-so-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelude-so/openapi/prelude-so-watch-api-openapi.yml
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
  domain: prelude.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prelude.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 15:01:53 2027 GMT
  host: prelude.so
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 13:52:18 2027 GMT
  host: docs.prelude.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: api.prelude.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Prelude Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prelude, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Prelude
provider_slug: prelude-so
slug: prelude-so-domain-security
source_filename: prelude-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prelude.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 15:01:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.prelude.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:52:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prelude.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: prelude.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: prelude.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prelude-so/security/prelude-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Number Verification
- Phone Verification
- OTP
- Authentication
- Fraud Prevention
- Two-Factor Authentication
- SMS
- Phone Number Lookup
---
