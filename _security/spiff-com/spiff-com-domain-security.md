---
api_specs:
- filename: spiff-com-authentication-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Authentication API
  slug: spiff-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-authentication-api-openapi.yml
- filename: spiff-com-connector-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Connector API
  slug: spiff-com-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-connector-api-openapi.yml
- filename: spiff-com-exports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Exports API
  slug: spiff-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-exports-api-openapi.yml
- filename: spiff-com-imports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Imports API
  slug: spiff-com-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-imports-api-openapi.yml
- filename: spiff-com-mapping-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Mapping API
  slug: spiff-com-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-mapping-api-openapi.yml
- filename: spiff-com-objects-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Objects API
  slug: spiff-com-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-objects-api-openapi.yml
- filename: spiff-com-reports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Reports API
  slug: spiff-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-reports-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: salesforce.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
  - notion
  - stripe
  - zoom
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: www.salesforce.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Salesforce Spiff Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salesforce Spiff, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Salesforce Spiff
provider_slug: spiff-com
slug: spiff-com-domain-security
source_filename: spiff-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.salesforce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: salesforce.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n  - notion\n  - stripe\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spiff-com/security/spiff-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Incentive Compensation Management
- Sales Commissions
- Sales Performance Management
- Revenue Operations
- Salesforce
- Sales Cloud
- Webhooks
---
