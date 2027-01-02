---
api_specs:
- filename: opera-inventory-api-openapi.yml
  format: yaml
  label: Opera Inventory API
  slug: opera-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opera/openapi/opera-inventory-api-openapi.yml
- filename: opera-marketing-api-openapi.yml
  format: yaml
  label: Opera Marketing API
  slug: opera-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opera/openapi/opera-marketing-api-openapi.yml
- filename: opera-report-api-openapi.yml
  format: yaml
  label: Opera Report API
  slug: opera-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opera/openapi/opera-report-api-openapi.yml
- filename: opera-dspreport-api-openapi.yml
  format: yaml
  label: Opera DSP Report API
  slug: opera-dspreport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opera/openapi/opera-dspreport-api-openapi.yml
- filename: opera-publisherreport-api-openapi.yml
  format: yaml
  label: Opera Publisher Report API
  slug: opera-publisherreport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opera/openapi/opera-publisherreport-api-openapi.yml
- filename: opera-upload-api-openapi.yml
  format: yaml
  label: Opera Upload API
  slug: opera-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opera/openapi/opera-upload-api-openapi.yml
- filename: opera-file-management-api-openapi.yml
  format: yaml
  label: Opera File Management API
  slug: opera-file-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opera/openapi/opera-file-management-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "trust-provider.com"
  - 0 iodef "mailto:hostmaster@opera.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opera.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: opera.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: doc.adx.opera.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  6 23:59:59 2027 GMT
  host: ofp.adx.opera.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Opera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opera, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Opera
provider_slug: opera
slug: opera-domain-security
source_filename: opera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\n- host: doc.adx.opera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: false\n- host: ofp.adx.opera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: opera.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"trust-provider.com\"\n  - 0 iodef \"mailto:hostmaster@opera.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opera/security/opera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer Technology
- Advertising
- AdTech
- Browser
- Monetization
- OpenRTB
- Marketing
- Mobile SDK
- Header Bidding
- Publisher Monetization
- Reporting
---
