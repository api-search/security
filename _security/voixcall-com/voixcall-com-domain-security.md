---
api_specs:
- filename: voixcall-com-account-api-openapi.yml
  format: yaml
  label: VoixCall Account API
  slug: voixcall-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-account-api-openapi.yml
- filename: voixcall-com-calls-api-openapi.yml
  format: yaml
  label: VoixCall Calls API
  slug: voixcall-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-calls-api-openapi.yml
- filename: voixcall-com-contacts-api-openapi.yml
  format: yaml
  label: VoixCall Contacts API
  slug: voixcall-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-contacts-api-openapi.yml
- filename: voixcall-com-credits-api-openapi.yml
  format: yaml
  label: VoixCall Credits API
  slug: voixcall-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-credits-api-openapi.yml
- filename: voixcall-com-messages-api-openapi.yml
  format: yaml
  label: VoixCall Messages API
  slug: voixcall-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-messages-api-openapi.yml
- filename: voixcall-com-numbers-api-openapi.yml
  format: yaml
  label: VoixCall Numbers API
  slug: voixcall-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-numbers-api-openapi.yml
- filename: voixcall-com-rates-api-openapi.yml
  format: yaml
  label: VoixCall Rates API
  slug: voixcall-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-rates-api-openapi.yml
- filename: voixcall-com-sign-up-api-openapi.yml
  format: yaml
  label: VoixCall Sign up API
  slug: voixcall-com-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-sign-up-api-openapi.yml
- filename: voixcall-com-transcripts-api-openapi.yml
  format: yaml
  label: VoixCall Transcripts API
  slug: voixcall-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-transcripts-api-openapi.yml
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
  domain: voixcall.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 01:45:53 2027 GMT
  host: voixcall.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 07:28:08 2027 GMT
  host: api.voixcall.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VoixCall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VoixCall, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VoixCall
provider_slug: voixcall-com
slug: voixcall-com-domain-security
source_filename: voixcall-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voixcall.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 01:45:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.voixcall.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:28:08 2027 GMT\n  hsts: null\ndomains:\n- domain: voixcall.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voixcall-com/security/voixcall-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telephony
- International Calls
- Software-as-a-Service
- Communications
---
