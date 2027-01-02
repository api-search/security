---
api_specs:
- filename: plinth-us-grants-data-analyze-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Analyze API
  slug: plinth-us-grants-data-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-analyze-api-openapi.yml
- filename: plinth-us-grants-data-grants-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Grants API
  slug: plinth-us-grants-data-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-grants-api-openapi.yml
- filename: plinth-us-grants-data-organizations-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Organizations API
  slug: plinth-us-grants-data-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-organizations-api-openapi.yml
- filename: plinth-us-grants-data-resolve-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Resolve API
  slug: plinth-us-grants-data-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-resolve-api-openapi.yml
- filename: plinth-us-grants-data-sql-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data SQL API
  slug: plinth-us-grants-data-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-sql-api-openapi.yml
- filename: plinth-us-grants-data-pulse-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Pulse API
  slug: plinth-us-grants-data-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-pulse-api-openapi.yml
- filename: plinth-us-grants-data-batch-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Batch API
  slug: plinth-us-grants-data-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-batch-api-openapi.yml
- filename: plinth-us-grants-data-credentials-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Credentials API
  slug: plinth-us-grants-data-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-credentials-api-openapi.yml
- filename: plinth-us-grants-data-meta-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Meta API
  slug: plinth-us-grants-data-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-meta-api-openapi.yml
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
  domain: useplinth.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 21:20:04 2027 GMT
  host: www.useplinth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 06:31:47 2027 GMT
  host: data.useplinth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Plinth US Grants Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plinth US Grants Data, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Plinth US Grants Data
provider_slug: plinth-us-grants-data
slug: plinth-us-grants-data-domain-security
source_filename: plinth-us-grants-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.useplinth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:20:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: data.useplinth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 06:31:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: useplinth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plinth-us-grants-data/security/plinth-us-grants-data-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Philanthropy
- Grants
- Non-Profit
- Foundations
- IRS 990
- Open Data
- Government Spending
- Research
- Agents
- REST
- JSON
- MCP
- SQL
---
