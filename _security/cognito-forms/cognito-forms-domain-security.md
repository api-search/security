---
api_specs:
- filename: cognito-forms-entries-api-openapi.yml
  format: yaml
  label: Cognito Forms Entries API
  slug: cognito-forms-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognito-forms/openapi/cognito-forms-entries-api-openapi.yml
- filename: cognito-forms-files-api-openapi.yml
  format: yaml
  label: Cognito Forms Files API
  slug: cognito-forms-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognito-forms/openapi/cognito-forms-files-api-openapi.yml
- filename: cognito-forms-forms-api-openapi.yml
  format: yaml
  label: Cognito Forms API
  slug: cognito-forms-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognito-forms/openapi/cognito-forms-forms-api-openapi.yml
- filename: cognito-forms-webhooks-api-openapi.yml
  format: yaml
  label: Cognito Forms Webhooks API
  slug: cognito-forms-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognito-forms/openapi/cognito-forms-webhooks-api-openapi.yml
- filename: cognito-forms-odata-api-openapi.yml
  format: yaml
  label: Cognito Forms O Data API
  slug: cognito-forms-odata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognito-forms/openapi/cognito-forms-odata-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:support@cognitoforms.com"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cognitoforms.com
  mta_sts: false
  mx: 1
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
  - stripe
hosts:
- cert_expires: Feb  7 14:48:38 2027 GMT
  host: www.cognitoforms.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 14:48:38 2027 GMT
  host: cognitoforms.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cognito Forms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cognito Forms, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cognito Forms
provider_slug: cognito-forms
slug: cognito-forms-domain-security
source_filename: cognito-forms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cognitoforms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:48:38 2027 GMT\n  hsts: null\n- host: cognitoforms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:48:38 2027 GMT\n  hsts: null\ndomains:\n- domain: cognitoforms.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:support@cognitoforms.com\"\n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cognito-forms/security/cognito-forms-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Forms
- Form Builder
- Form Entries
- Workflow Automation
- Data Collection
- OData
---
