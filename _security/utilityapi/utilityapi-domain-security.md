---
api_specs:
- filename: utilityapi-accounting-api-openapi.yml
  format: yaml
  label: UtilityAPI Accounting API
  slug: utilityapi-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityapi/openapi/utilityapi-accounting-api-openapi.yml
- filename: utilityapi-authorizations-api-openapi.yml
  format: yaml
  label: UtilityAPI Authorizations API
  slug: utilityapi-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityapi/openapi/utilityapi-authorizations-api-openapi.yml
- filename: utilityapi-bills-api-openapi.yml
  format: yaml
  label: UtilityAPI Bills API
  slug: utilityapi-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityapi/openapi/utilityapi-bills-api-openapi.yml
- filename: utilityapi-events-api-openapi.yml
  format: yaml
  label: UtilityAPI Events API
  slug: utilityapi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityapi/openapi/utilityapi-events-api-openapi.yml
- filename: utilityapi-files-api-openapi.yml
  format: yaml
  label: UtilityAPI Files API
  slug: utilityapi-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityapi/openapi/utilityapi-files-api-openapi.yml
- filename: utilityapi-forms-api-openapi.yml
  format: yaml
  label: UtilityAPI Forms API
  slug: utilityapi-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityapi/openapi/utilityapi-forms-api-openapi.yml
- filename: utilityapi-intervals-api-openapi.yml
  format: yaml
  label: UtilityAPI Intervals API
  slug: utilityapi-intervals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityapi/openapi/utilityapi-intervals-api-openapi.yml
- filename: utilityapi-meters-api-openapi.yml
  format: yaml
  label: UtilityAPI Meters API
  slug: utilityapi-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityapi/openapi/utilityapi-meters-api-openapi.yml
- filename: utilityapi-templates-api-openapi.yml
  format: yaml
  label: UtilityAPI Templates API
  slug: utilityapi-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityapi/openapi/utilityapi-templates-api-openapi.yml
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
  domain: utilityapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - twilio
hosts:
- cert_expires: Feb 25 17:10:35 2027 GMT
  host: utilityapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UtilityAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UtilityAPI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UtilityAPI
provider_slug: utilityapi
slug: utilityapi-domain-security
source_filename: utilityapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: utilityapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:10:35 2027 GMT\n  hsts: false\ndomains:\n- domain: utilityapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/utilityapi/security/utilityapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Utilities
- Green Button
- Billing Data
- Meter Data
- Clean Energy
---
