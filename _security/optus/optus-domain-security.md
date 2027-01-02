---
api_specs:
- filename: optus-delete-multiple-lists-api-openapi.yml
  format: yaml
  label: Optus Delete Multiple Lists API
  slug: optus-delete-multiple-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-delete-multiple-lists-api-openapi.yml
- filename: optus-documentation-api-openapi.yml
  format: yaml
  label: Optus Documentation API
  slug: optus-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-documentation-api-openapi.yml
- filename: optus-lists-api-openapi.yml
  format: yaml
  label: Optus Lists API
  slug: optus-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-lists-api-openapi.yml
- filename: optus-messages-api-openapi.yml
  format: yaml
  label: Optus Messages API
  slug: optus-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-messages-api-openapi.yml
- filename: optus-report-api-openapi.yml
  format: yaml
  label: Optus Report API
  slug: optus-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-report-api-openapi.yml
- filename: optus-scheduled-campaigns-api-openapi.yml
  format: yaml
  label: Optus Scheduled Campaigns API
  slug: optus-scheduled-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-scheduled-campaigns-api-openapi.yml
- filename: optus-services-api-openapi.yml
  format: yaml
  label: Optus Services API
  slug: optus-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-services-api-openapi.yml
- filename: optus-status-api-openapi.yml
  format: yaml
  label: Optus Status API
  slug: optus-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-status-api-openapi.yml
- filename: optus-templates-api-openapi.yml
  format: yaml
  label: Optus Templates API
  slug: optus-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-templates-api-openapi.yml
- filename: optus-healthz-api-openapi.yml
  format: yaml
  label: Optus Healthz API
  slug: optus-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optus/openapi/optus-healthz-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:infosec@optus.com.au"
  - 0 issue "globalsign.com"
  - 128 issuewild "securetrust.com"
  - 0 issue "sectigo.com"
  - 0 issuewild "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: optus.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - facebook
  - globalsign
  - google
  - postman
hosts:
- cert_expires: Jun 30 23:59:59 2027 GMT
  host: www.optus.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: sms.optus.com.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: api.sms.optus.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Optus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Optus, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Optus
provider_slug: optus
slug: optus-domain-security
source_filename: optus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.optus.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 23:59:59 2027 GMT\n  hsts: null\n- host: sms.optus.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sms.optus.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: optus.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:infosec@optus.com.au\"\n  - 0 issue \"globalsign.com\"\n  - 128 issuewild \"securetrust.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n\
  \  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - facebook\n  - globalsign\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/optus/security/optus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Australia
- Mobile Network Operator
- Messaging
- SMS
- MMS
- Two-Factor Authentication
- Network APIs
- CAMARA
- Open Gateway
- IoT
- 5G
- Broadband
- Satellite
- Enterprise
---
