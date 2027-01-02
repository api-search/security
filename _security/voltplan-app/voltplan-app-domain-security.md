---
api_specs:
- filename: voltplan-app-account-api-openapi.yml
  format: yaml
  label: VoltPlan Account API
  slug: voltplan-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-account-api-openapi.yml
- filename: voltplan-app-admin-affiliate-api-openapi.yml
  format: yaml
  label: VoltPlan Admin Affiliate API
  slug: voltplan-app-admin-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-admin-affiliate-api-openapi.yml
- filename: voltplan-app-admin-catalog-tools-api-openapi.yml
  format: yaml
  label: VoltPlan Admin Catalog Tools API
  slug: voltplan-app-admin-catalog-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-admin-catalog-tools-api-openapi.yml
- filename: voltplan-app-admin-components-api-openapi.yml
  format: yaml
  label: VoltPlan Admin Components API
  slug: voltplan-app-admin-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-admin-components-api-openapi.yml
- filename: voltplan-app-catalog-api-openapi.yml
  format: yaml
  label: VoltPlan Catalog API
  slug: voltplan-app-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-catalog-api-openapi.yml
- filename: voltplan-app-generators-api-openapi.yml
  format: yaml
  label: VoltPlan Generators API
  slug: voltplan-app-generators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-generators-api-openapi.yml
- filename: voltplan-app-mcp-api-openapi.yml
  format: yaml
  label: VoltPlan MCP API
  slug: voltplan-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-mcp-api-openapi.yml
- filename: voltplan-app-ops-api-openapi.yml
  format: yaml
  label: VoltPlan Ops API
  slug: voltplan-app-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-ops-api-openapi.yml
- filename: voltplan-app-redirects-api-openapi.yml
  format: yaml
  label: VoltPlan Redirects API
  slug: voltplan-app-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-redirects-api-openapi.yml
- filename: voltplan-app-sharing-api-openapi.yml
  format: yaml
  label: VoltPlan Sharing API
  slug: voltplan-app-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltplan-app/openapi/voltplan-app-sharing-api-openapi.yml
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
  domain: voltplan.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 22:15:38 2027 GMT
  host: voltplan.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VoltPlan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VoltPlan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VoltPlan
provider_slug: voltplan-app
slug: voltplan-app-domain-security
source_filename: voltplan-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voltplan.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 22:15:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: voltplan.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voltplan-app/security/voltplan-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Electrical
- RV
- Boat
- Off-Grid
- Wiring
---
