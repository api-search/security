---
api_specs:
- filename: shipbastion-com-ai-agents-api-openapi.yml
  format: yaml
  label: ShipBastion AI Agents API
  slug: shipbastion-com-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-ai-agents-api-openapi.yml
- filename: shipbastion-com-ai-api-openapi.yml
  format: yaml
  label: ShipBastion AI API
  slug: shipbastion-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-ai-api-openapi.yml
- filename: shipbastion-com-data-api-openapi.yml
  format: yaml
  label: ShipBastion Data API
  slug: shipbastion-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-data-api-openapi.yml
- filename: shipbastion-com-defi-api-openapi.yml
  format: yaml
  label: ShipBastion De Fi API
  slug: shipbastion-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-defi-api-openapi.yml
- filename: shipbastion-com-finance-api-openapi.yml
  format: yaml
  label: ShipBastion Finance API
  slug: shipbastion-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-finance-api-openapi.yml
- filename: shipbastion-com-health-api-openapi.yml
  format: yaml
  label: ShipBastion Health API
  slug: shipbastion-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-health-api-openapi.yml
- filename: shipbastion-com-intelligence-api-openapi.yml
  format: yaml
  label: ShipBastion Intelligence API
  slug: shipbastion-com-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-intelligence-api-openapi.yml
- filename: shipbastion-com-predictionmarkets-api-openapi.yml
  format: yaml
  label: ShipBastion Prediction Markets API
  slug: shipbastion-com-predictionmarkets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-predictionmarkets-api-openapi.yml
- filename: shipbastion-com-samples-api-openapi.yml
  format: yaml
  label: ShipBastion Samples API
  slug: shipbastion-com-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-samples-api-openapi.yml
- filename: shipbastion-com-security-api-openapi.yml
  format: yaml
  label: ShipBastion Security API
  slug: shipbastion-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-security-api-openapi.yml
- filename: shipbastion-com-tools-api-openapi.yml
  format: yaml
  label: ShipBastion Tools API
  slug: shipbastion-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-tools-api-openapi.yml
- filename: shipbastion-com-verification-api-openapi.yml
  format: yaml
  label: ShipBastion Verification API
  slug: shipbastion-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-verification-api-openapi.yml
- filename: shipbastion-com-web-api-openapi.yml
  format: yaml
  label: ShipBastion Web API
  slug: shipbastion-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-web-api-openapi.yml
- filename: shipbastion-com-well-known-api-openapi.yml
  format: yaml
  label: ShipBastion .well Known API
  slug: shipbastion-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipbastion-com/openapi/shipbastion-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shipbastion.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 18:49:43 2027 GMT
  host: shipbastion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ShipBastion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShipBastion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ShipBastion
provider_slug: shipbastion-com
slug: shipbastion-com-domain-security
source_filename: shipbastion-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shipbastion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:49:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shipbastion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipbastion-com/security/shipbastion-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Email Deliverability
- DMARC
- AI Search
- Geo
- MCP
- x402
- Website Auditing
- Developer Tools
---
