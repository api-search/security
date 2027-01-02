---
api_specs:
- filename: factreason-com-apis-api-openapi.yml
  format: yaml
  label: FactReason APIs API
  slug: factreason-com-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-apis-api-openapi.yml
- filename: factreason-com-balance-api-openapi.yml
  format: yaml
  label: FactReason Balance API
  slug: factreason-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-balance-api-openapi.yml
- filename: factreason-com-components-api-openapi.yml
  format: yaml
  label: FactReason Components API
  slug: factreason-com-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-components-api-openapi.yml
- filename: factreason-com-discover-api-openapi.yml
  format: yaml
  label: FactReason Discover API
  slug: factreason-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-discover-api-openapi.yml
- filename: factreason-com-health-api-openapi.yml
  format: yaml
  label: FactReason Health API
  slug: factreason-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-health-api-openapi.yml
- filename: factreason-com-keys-api-openapi.yml
  format: yaml
  label: FactReason Keys API
  slug: factreason-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-keys-api-openapi.yml
- filename: factreason-com-mcp-api-openapi.yml
  format: yaml
  label: FactReason MCP API
  slug: factreason-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-mcp-api-openapi.yml
- filename: factreason-com-packages-api-openapi.yml
  format: yaml
  label: FactReason Packages API
  slug: factreason-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-packages-api-openapi.yml
- filename: factreason-com-pricing-api-openapi.yml
  format: yaml
  label: FactReason Pricing API
  slug: factreason-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-pricing-api-openapi.yml
- filename: factreason-com-report-error-api-openapi.yml
  format: yaml
  label: FactReason Report Error API
  slug: factreason-com-report-error-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-report-error-api-openapi.yml
- filename: factreason-com-search-api-openapi.yml
  format: yaml
  label: FactReason Search API
  slug: factreason-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-search-api-openapi.yml
- filename: factreason-com-stats-api-openapi.yml
  format: yaml
  label: FactReason Stats API
  slug: factreason-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-stats-api-openapi.yml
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
  domain: factreason.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 11:43:25 2027 GMT
  host: factreason.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FactReason Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FactReason, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FactReason
provider_slug: factreason-com
slug: factreason-com-domain-security
source_filename: factreason-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: factreason.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 11:43:25 2027 GMT\n  hsts: false\ndomains:\n- domain: factreason.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/factreason-com/security/factreason-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Reference Data
- AI Agents
- Dependency Management
- API Catalog
- Upgrade Advisories
- Metered API
---
