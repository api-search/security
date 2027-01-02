---
api_specs:
- filename: altss-com-commercial-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Commercial Catalog.json API
  slug: altss-com-commercial-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-commercial-catalog-json-api-openapi.yml
- filename: altss-com-console-authorization-api-openapi.yml
  format: yaml
  label: Altss Console authorization API
  slug: altss-com-console-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-authorization-api-openapi.yml
- filename: altss-com-console-mcp-api-openapi.yml
  format: yaml
  label: Altss Console MCP API
  slug: altss-com-console-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-mcp-api-openapi.yml
- filename: altss-com-console-rest-api-openapi.yml
  format: yaml
  label: Altss Console REST API
  slug: altss-com-console-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-rest-api-openapi.yml
- filename: altss-com-data-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Data Catalog.json API
  slug: altss-com-data-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-data-catalog-json-api-openapi.yml
- filename: altss-com-public-api-openapi.yml
  format: yaml
  label: Altss Public API
  slug: altss-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-public-api-openapi.yml
- filename: altss-com-public-profile-batch-reads-api-openapi.yml
  format: yaml
  label: Altss Public profile batch reads API
  slug: altss-com-public-profile-batch-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-public-profile-batch-reads-api-openapi.yml
- filename: altss-com-sandbox-api-openapi.yml
  format: yaml
  label: Altss Sandbox API
  slug: altss-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-sandbox-api-openapi.yml
- filename: altss-com-schemas-api-openapi.yml
  format: yaml
  label: Altss Schemas API
  slug: altss-com-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-schemas-api-openapi.yml
- filename: altss-com-task-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Task Catalog.json API
  slug: altss-com-task-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-task-catalog-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: altss.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Mar 16 15:42:19 2027 GMT
  host: altss.com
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
name: Altss Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Altss, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Altss
provider_slug: altss-com
slug: altss-com-domain-security
source_filename: altss-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: altss.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 15:42:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: altss.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/altss-com/security/altss-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Private-Market
- Data Intelligence
- Investor
- Private Markets
- Family Offices
- Institutional Investors
- Investor Research
- MCP
---
