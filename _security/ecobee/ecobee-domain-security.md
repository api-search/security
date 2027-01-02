---
api_specs:
- filename: ecobee-authorization-api-openapi.yml
  format: yaml
  label: ecobee Authorization API
  slug: ecobee-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecobee/openapi/ecobee-authorization-api-openapi.yml
- filename: ecobee-demand-response-api-openapi.yml
  format: yaml
  label: ecobee Demand Response API
  slug: ecobee-demand-response-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecobee/openapi/ecobee-demand-response-api-openapi.yml
- filename: ecobee-group-api-openapi.yml
  format: yaml
  label: ecobee Group API
  slug: ecobee-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecobee/openapi/ecobee-group-api-openapi.yml
- filename: ecobee-hierarchy-api-openapi.yml
  format: yaml
  label: ecobee Hierarchy API
  slug: ecobee-hierarchy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecobee/openapi/ecobee-hierarchy-api-openapi.yml
- filename: ecobee-reports-api-openapi.yml
  format: yaml
  label: ecobee Reports API
  slug: ecobee-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecobee/openapi/ecobee-reports-api-openapi.yml
- filename: ecobee-thermostat-api-openapi.yml
  format: yaml
  label: ecobee Thermostat API
  slug: ecobee-thermostat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecobee/openapi/ecobee-thermostat-api-openapi.yml
- filename: ecobee-thermostat-update-api-openapi.yml
  format: yaml
  label: ecobee Thermostat Update API
  slug: ecobee-thermostat-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecobee/openapi/ecobee-thermostat-update-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "globalsign.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "sectigo.com"
  - 0 issue "comodoca.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ecobee.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar 12 00:10:32 2027 GMT
  host: www.ecobee.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 18:27:03 2027 GMT
  host: api.ecobee.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ecobee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ecobee, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ecobee
provider_slug: ecobee
slug: ecobee-domain-security
source_filename: ecobee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ecobee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 00:10:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ecobee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 18:27:03 2027 GMT\n  hsts: null\ndomains:\n- domain: ecobee.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecobee/security/ecobee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Smart Home
- Thermostat
- IoT
- HVAC
- Energy
- Home Automation
- Demand Response
---
