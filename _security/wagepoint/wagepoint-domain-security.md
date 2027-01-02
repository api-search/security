---
api_specs:
- filename: wagepoint-companies-api-openapi.yml
  format: yaml
  label: Wagepoint Companies API
  slug: wagepoint-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagepoint/openapi/wagepoint-companies-api-openapi.yml
- filename: wagepoint-health-api-openapi.yml
  format: yaml
  label: Wagepoint Health API
  slug: wagepoint-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagepoint/openapi/wagepoint-health-api-openapi.yml
- filename: wagepoint-mcp-api-openapi.yml
  format: yaml
  label: Wagepoint MCP API
  slug: wagepoint-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagepoint/openapi/wagepoint-mcp-api-openapi.yml
- filename: wagepoint-pay-groups-api-openapi.yml
  format: yaml
  label: Wagepoint Pay Groups API
  slug: wagepoint-pay-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagepoint/openapi/wagepoint-pay-groups-api-openapi.yml
- filename: wagepoint-persons-api-openapi.yml
  format: yaml
  label: Wagepoint Persons API
  slug: wagepoint-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagepoint/openapi/wagepoint-persons-api-openapi.yml
- filename: wagepoint-time-entries-api-openapi.yml
  format: yaml
  label: Wagepoint Time Entries API
  slug: wagepoint-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagepoint/openapi/wagepoint-time-entries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wagepoint.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jun 26 21:32:38 2027 GMT
  host: wagepoint.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  6 23:59:59 2027 GMT
  host: api.wagepoint.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wagepoint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wagepoint, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Wagepoint
provider_slug: wagepoint
slug: wagepoint-domain-security
source_filename: wagepoint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wagepoint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 21:32:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wagepoint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: wagepoint.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wagepoint/security/wagepoint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Payroll
- Canada
- Software-as-a-Service
- Small Business
---
