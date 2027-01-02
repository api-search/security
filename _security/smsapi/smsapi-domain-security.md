---
api_specs:
- filename: smsapi-blacklist-api-openapi.yml
  format: yaml
  label: SMSAPI Blacklist API
  slug: smsapi-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-blacklist-api-openapi.yml
- filename: smsapi-contacts-api-openapi.yml
  format: yaml
  label: SMSAPI Contacts API
  slug: smsapi-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-contacts-api-openapi.yml
- filename: smsapi-hlr-api-openapi.yml
  format: yaml
  label: SMSAPI HLR API
  slug: smsapi-hlr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-hlr-api-openapi.yml
- filename: smsapi-mms-api-openapi.yml
  format: yaml
  label: SMSAPI MMS API
  slug: smsapi-mms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-mms-api-openapi.yml
- filename: smsapi-profile-api-openapi.yml
  format: yaml
  label: SMSAPI Profile API
  slug: smsapi-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-profile-api-openapi.yml
- filename: smsapi-sender-names-api-openapi.yml
  format: yaml
  label: SMSAPI Sender Names API
  slug: smsapi-sender-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-sender-names-api-openapi.yml
- filename: smsapi-short-urls-api-openapi.yml
  format: yaml
  label: SMSAPI Short URLs API
  slug: smsapi-short-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-short-urls-api-openapi.yml
- filename: smsapi-sms-api-openapi.yml
  format: yaml
  label: SMSAPI SMS API
  slug: smsapi-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-sms-api-openapi.yml
- filename: smsapi-subusers-api-openapi.yml
  format: yaml
  label: SMSAPI Subusers API
  slug: smsapi-subusers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-subusers-api-openapi.yml
- filename: smsapi-vms-api-openapi.yml
  format: yaml
  label: SMSAPI VMS API
  slug: smsapi-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-vms-api-openapi.yml
- filename: smsapi-2-fa-api-openapi.yml
  format: yaml
  label: SMSAPI 2 FA API
  slug: smsapi-2-fa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsapi/openapi/smsapi-2-fa-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smsapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smsapi.eu
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 10:32:32 2027 GMT
  host: www.smsapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 10:32:32 2027 GMT
  host: api.smsapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: api.smsapi.eu
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SMSAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMSAPI, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SMSAPI
provider_slug: smsapi
slug: smsapi-domain-security
source_filename: smsapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:32:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  4 10:32:32 2027 GMT\n  hsts: null\n- host: api.smsapi.eu\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: smsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: smsapi.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smsapi/security/smsapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- SMS
- MMS
- Voice
- 2FA
- Bulk Messaging
- Communications
- CPaaS
---
