---
api_specs:
- filename: smartsheet-columns-api-openapi.yml
  format: yaml
  label: Smartsheet Columns API
  slug: smartsheet-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartsheet/openapi/smartsheet-columns-api-openapi.yml
- filename: smartsheet-reports-api-openapi.yml
  format: yaml
  label: Smartsheet Reports API
  slug: smartsheet-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartsheet/openapi/smartsheet-reports-api-openapi.yml
- filename: smartsheet-rows-api-openapi.yml
  format: yaml
  label: Smartsheet Rows API
  slug: smartsheet-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartsheet/openapi/smartsheet-rows-api-openapi.yml
- filename: smartsheet-sheets-api-openapi.yml
  format: yaml
  label: Smartsheet Sheets API
  slug: smartsheet-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartsheet/openapi/smartsheet-sheets-api-openapi.yml
- filename: smartsheet-webhooks-api-openapi.yml
  format: yaml
  label: Smartsheet Webhooks API
  slug: smartsheet-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartsheet/openapi/smartsheet-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@smartsheet.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smartsheet.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 26 16:21:24 2027 GMT
  host: www.smartsheet.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 21:11:19 2027 GMT
  host: developers.smartsheet.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: api.smartsheet.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smartsheet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smartsheet, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Smartsheet
provider_slug: smartsheet
slug: smartsheet-domain-security
source_filename: smartsheet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smartsheet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:21:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developers.smartsheet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 21:11:19 2027 GMT\n  hsts: false\n- host: api.smartsheet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: smartsheet.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@smartsheet.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n\
  \  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartsheet/security/smartsheet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Work Management
- Project Management
- Collaboration
- Productivity
- Workflow Automation
- Spreadsheets
---
