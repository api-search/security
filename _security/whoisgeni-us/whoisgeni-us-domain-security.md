---
api_specs:
- filename: whoisgeni-us-account-api-openapi.yml
  format: yaml
  label: whoisgeni-us Account API
  slug: whoisgeni-us-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-account-api-openapi.yml
- filename: whoisgeni-us-analysis-api-openapi.yml
  format: yaml
  label: whoisgeni-us Analysis API
  slug: whoisgeni-us-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-analysis-api-openapi.yml
- filename: whoisgeni-us-authentication-api-openapi.yml
  format: yaml
  label: whoisgeni-us Authentication API
  slug: whoisgeni-us-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-authentication-api-openapi.yml
- filename: whoisgeni-us-billing-api-openapi.yml
  format: yaml
  label: whoisgeni-us Billing API
  slug: whoisgeni-us-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-billing-api-openapi.yml
- filename: whoisgeni-us-byok-api-openapi.yml
  format: yaml
  label: whoisgeni-us Byok API
  slug: whoisgeni-us-byok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-byok-api-openapi.yml
- filename: whoisgeni-us-correlation-api-openapi.yml
  format: yaml
  label: whoisgeni-us Correlation API
  slug: whoisgeni-us-correlation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-correlation-api-openapi.yml
- filename: whoisgeni-us-domains-api-openapi.yml
  format: yaml
  label: whoisgeni-us Domains API
  slug: whoisgeni-us-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-domains-api-openapi.yml
- filename: whoisgeni-us-entities-api-openapi.yml
  format: yaml
  label: whoisgeni-us Entities API
  slug: whoisgeni-us-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-entities-api-openapi.yml
- filename: whoisgeni-us-health-api-openapi.yml
  format: yaml
  label: whoisgeni-us Health API
  slug: whoisgeni-us-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-health-api-openapi.yml
- filename: whoisgeni-us-jobs-api-openapi.yml
  format: yaml
  label: whoisgeni-us Jobs API
  slug: whoisgeni-us-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-jobs-api-openapi.yml
- filename: whoisgeni-us-mcp-api-openapi.yml
  format: yaml
  label: whoisgeni-us MCP API
  slug: whoisgeni-us-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-mcp-api-openapi.yml
- filename: whoisgeni-us-schema-templates-api-openapi.yml
  format: yaml
  label: whoisgeni-us Schema Templates API
  slug: whoisgeni-us-schema-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-schema-templates-api-openapi.yml
- filename: whoisgeni-us-webhooks-api-openapi.yml
  format: yaml
  label: whoisgeni-us Webhooks API
  slug: whoisgeni-us-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoisgeni-us/openapi/whoisgeni-us-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whoisgeni.us
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: whoisgeni.us
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: api.whoisgeni.us
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: whoisgeni-us Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for whoisgeni-us, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: whoisgeni-us
provider_slug: whoisgeni-us
slug: whoisgeni-us-domain-security
source_filename: whoisgeni-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whoisgeni.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.whoisgeni.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: whoisgeni.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whoisgeni-us/security/whoisgeni-us-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Domain Intelligence
- Security
- Compliance
- Data Enrichment
---
