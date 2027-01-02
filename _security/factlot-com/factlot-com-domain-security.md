---
api_specs:
- filename: factlot-com-audit-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Audit API
  slug: factlot-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-audit-api-openapi.yml
- filename: factlot-com-calc-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Calc API
  slug: factlot-com-calc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-calc-api-openapi.yml
- filename: factlot-com-comps-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Comps API
  slug: factlot-com-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-comps-api-openapi.yml
- filename: factlot-com-doc-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Doc API
  slug: factlot-com-doc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-doc-api-openapi.yml
- filename: factlot-com-estoppel-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Estoppel API
  slug: factlot-com-estoppel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-estoppel-api-openapi.yml
- filename: factlot-com-facts-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Facts API
  slug: factlot-com-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-facts-api-openapi.yml
- filename: factlot-com-id-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server ID API
  slug: factlot-com-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-id-api-openapi.yml
- filename: factlot-com-registry-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Registry API
  slug: factlot-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-registry-api-openapi.yml
- filename: factlot-com-rent-roll-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Rent Roll API
  slug: factlot-com-rent-roll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-rent-roll-api-openapi.yml
- filename: factlot-com-report-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Report API
  slug: factlot-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-report-api-openapi.yml
- filename: factlot-com-reports-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Reports API
  slug: factlot-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-reports-api-openapi.yml
- filename: factlot-com-rules-api-openapi.yml
  format: yaml
  label: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Rules API
  slug: factlot-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factlot-com/openapi/factlot-com-rules-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: factlot.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 03:33:39 2027 GMT
  host: factlot.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FactLot — Houston & US Commercial Real Estate (CRE) MCP Server, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: FactLot — Houston & US Commercial Real Estate (CRE) MCP Server
provider_slug: factlot-com
slug: factlot-com-domain-security
source_filename: factlot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: factlot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 03:33:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: factlot.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/factlot-com/security/factlot-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- RealEstate
- AI
- Data
- Commercial
- Houston
---
