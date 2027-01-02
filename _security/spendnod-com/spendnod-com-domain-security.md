---
api_specs:
- filename: spendnod-com-activity-api-openapi.yml
  format: yaml
  label: SpendNod Activity API
  slug: spendnod-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-activity-api-openapi.yml
- filename: spendnod-com-agents-api-openapi.yml
  format: yaml
  label: SpendNod Agents API
  slug: spendnod-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-agents-api-openapi.yml
- filename: spendnod-com-authorization-api-openapi.yml
  format: yaml
  label: SpendNod Authorization API
  slug: spendnod-com-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-authorization-api-openapi.yml
- filename: spendnod-com-dashboard-api-openapi.yml
  format: yaml
  label: SpendNod Dashboard API
  slug: spendnod-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-dashboard-api-openapi.yml
- filename: spendnod-com-meta-api-openapi.yml
  format: yaml
  label: SpendNod Meta API
  slug: spendnod-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-meta-api-openapi.yml
- filename: spendnod-com-oauth-api-openapi.yml
  format: yaml
  label: SpendNod OAuth API
  slug: spendnod-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-oauth-api-openapi.yml
- filename: spendnod-com-requests-api-openapi.yml
  format: yaml
  label: SpendNod Requests API
  slug: spendnod-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-requests-api-openapi.yml
- filename: spendnod-com-rules-api-openapi.yml
  format: yaml
  label: SpendNod Rules API
  slug: spendnod-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-rules-api-openapi.yml
- filename: spendnod-com-usage-api-openapi.yml
  format: yaml
  label: SpendNod Usage API
  slug: spendnod-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-usage-api-openapi.yml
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
  domain: spendnod.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 12:51:57 2027 GMT
  host: spendnod.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 17:10:00 2027 GMT
  host: api.spendnod.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SpendNod Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpendNod, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SpendNod
provider_slug: spendnod-com
slug: spendnod-com-domain-security
source_filename: spendnod-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spendnod.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:51:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.spendnod.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 17:10:00 2027 GMT\n  hsts: null\ndomains:\n- domain: spendnod.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spendnod-com/security/spendnod-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Open Source
- Authorization
- Artificial Intelligence
- Gateways
- MCP
---
