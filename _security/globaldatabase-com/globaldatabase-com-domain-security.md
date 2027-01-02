---
api_specs:
- filename: globaldatabase-com-autocomplete-api-openapi.yml
  format: yaml
  label: Global Database Autocomplete API
  slug: globaldatabase-com-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-autocomplete-api-openapi.yml
- filename: globaldatabase-com-company-by-linkedin-api-openapi.yml
  format: yaml
  label: Global Database Company By Linkedin API
  slug: globaldatabase-com-company-by-linkedin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-by-linkedin-api-openapi.yml
- filename: globaldatabase-com-company-by-url-api-openapi.yml
  format: yaml
  label: Global Database Company By Url API
  slug: globaldatabase-com-company-by-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-by-url-api-openapi.yml
- filename: globaldatabase-com-company-details-api-openapi.yml
  format: yaml
  label: Global Database Company Details API
  slug: globaldatabase-com-company-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-details-api-openapi.yml
- filename: globaldatabase-com-company-financials-api-openapi.yml
  format: yaml
  label: Global Database Company Financials API
  slug: globaldatabase-com-company-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-financials-api-openapi.yml
- filename: globaldatabase-com-company-ownership-api-openapi.yml
  format: yaml
  label: Global Database Company Ownership API
  slug: globaldatabase-com-company-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-ownership-api-openapi.yml
- filename: globaldatabase-com-fastapi-api-openapi.yml
  format: yaml
  label: Global Database Fast API
  slug: globaldatabase-com-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-fastapi-api-openapi.yml
- filename: globaldatabase-com-health-api-openapi.yml
  format: yaml
  label: Global Database Health API
  slug: globaldatabase-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-health-api-openapi.yml
- filename: globaldatabase-com-nomenclature-api-openapi.yml
  format: yaml
  label: Global Database Nomenclature API
  slug: globaldatabase-com-nomenclature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-nomenclature-api-openapi.yml
- filename: globaldatabase-com-oauth-api-openapi.yml
  format: yaml
  label: Global Database OAuth API
  slug: globaldatabase-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-oauth-api-openapi.yml
- filename: globaldatabase-com-playground-api-openapi.yml
  format: yaml
  label: Global Database Playground API
  slug: globaldatabase-com-playground-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-playground-api-openapi.yml
- filename: globaldatabase-com-prospecting-api-openapi.yml
  format: yaml
  label: Global Database Prospecting API
  slug: globaldatabase-com-prospecting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-prospecting-api-openapi.yml
- filename: globaldatabase-com-verify-token-api-openapi.yml
  format: yaml
  label: Global Database Verify Token API
  slug: globaldatabase-com-verify-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-verify-token-api-openapi.yml
- filename: globaldatabase-com-well-known-api-openapi.yml
  format: yaml
  label: Global Database .well Known API
  slug: globaldatabase-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-well-known-api-openapi.yml
- filename: globaldatabase-com-osb-api-openapi.yml
  format: yaml
  label: Global Database Osb API
  slug: globaldatabase-com-osb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-osb-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: globaldatabase.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 14 14:23:28 2027 GMT
  host: www.globaldatabase.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 03:40:03 2027 GMT
  host: api.globaldatabase.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Global Database Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Global Database, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Global Database
provider_slug: globaldatabase-com
slug: globaldatabase-com-domain-security
source_filename: globaldatabase-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.globaldatabase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:23:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: api.globaldatabase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 03:40:03 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: globaldatabase.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/globaldatabase-com/security/globaldatabase-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Company Data
- KYB
- Compliance
- Business Verification
- Beneficial Ownership
- Finance
- Credit Risk
- Data Enrichment
- Prospecting
- Webhook
- MCP
- AI Agents
- United Kingdom
---
