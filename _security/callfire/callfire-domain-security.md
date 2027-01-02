---
api_specs:
- filename: callfire-callfire-api-api-openapi.yml
  format: yaml
  label: Callfire Callfire API
  slug: callfire-callfire-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-callfire-api-api-openapi.yml
- filename: callfire-callfirexml-api-openapi.yml
  format: yaml
  label: Callfire Callfirexml API
  slug: callfire-callfirexml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-callfirexml-api-openapi.yml
- filename: callfire-calls-api-openapi.yml
  format: yaml
  label: Callfire Calls API
  slug: callfire-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-calls-api-openapi.yml
- filename: callfire-campaign-api-openapi.yml
  format: yaml
  label: Callfire Campaign API
  slug: callfire-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-campaign-api-openapi.yml
- filename: callfire-contacts-api-openapi.yml
  format: yaml
  label: Callfire Contacts API
  slug: callfire-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-contacts-api-openapi.yml
- filename: callfire-files-api-openapi.yml
  format: yaml
  label: Callfire Files API
  slug: callfire-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-files-api-openapi.yml
- filename: callfire-inbound-api-openapi.yml
  format: yaml
  label: Callfire Inbound API
  slug: callfire-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-inbound-api-openapi.yml
- filename: callfire-me-api-openapi.yml
  format: yaml
  label: Callfire Me API
  slug: callfire-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-me-api-openapi.yml
- filename: callfire-reports-api-openapi.yml
  format: yaml
  label: Callfire Reports API
  slug: callfire-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-reports-api-openapi.yml
- filename: callfire-service-api-openapi.yml
  format: yaml
  label: Callfire Service API
  slug: callfire-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-service-api-openapi.yml
- filename: callfire-sms-api-openapi.yml
  format: yaml
  label: Callfire Sms API
  slug: callfire-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-sms-api-openapi.yml
- filename: callfire-utils-api-openapi.yml
  format: yaml
  label: Callfire Utils API
  slug: callfire-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callfire/openapi/callfire-utils-api-openapi.yml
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
  domain: callfire.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.callfire.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 22:52:35 2027 GMT
  host: developers.callfire.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: api.callfire.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Callfire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Callfire, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Callfire
provider_slug: callfire
slug: callfire-domain-security
source_filename: callfire-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.callfire.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.callfire.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 22:52:35 2027 GMT\n  hsts: false\n- host: api.callfire.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: callfire.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/callfire/security/callfire-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Communications
- Cloud
- Messaging
- Voice
---
