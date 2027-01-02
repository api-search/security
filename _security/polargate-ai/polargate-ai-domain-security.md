---
api_specs:
- filename: polargate-ai-cases-json-api-openapi.yml
  format: yaml
  label: Polargate Cases.json API
  slug: polargate-ai-cases-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-cases-json-api-openapi.yml
- filename: polargate-ai-index-json-api-openapi.yml
  format: yaml
  label: Polargate Index.json API
  slug: polargate-ai-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-index-json-api-openapi.yml
- filename: polargate-ai-industries-json-api-openapi.yml
  format: yaml
  label: Polargate Industries.json API
  slug: polargate-ai-industries-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-industries-json-api-openapi.yml
- filename: polargate-ai-insights-json-api-openapi.yml
  format: yaml
  label: Polargate Insights.json API
  slug: polargate-ai-insights-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-insights-json-api-openapi.yml
- filename: polargate-ai-locations-json-api-openapi.yml
  format: yaml
  label: Polargate Locations.json API
  slug: polargate-ai-locations-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-locations-json-api-openapi.yml
- filename: polargate-ai-mcp-api-openapi.yml
  format: yaml
  label: Polargate MCP API
  slug: polargate-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-mcp-api-openapi.yml
- filename: polargate-ai-pages-json-api-openapi.yml
  format: yaml
  label: Polargate Pages.json API
  slug: polargate-ai-pages-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-pages-json-api-openapi.yml
- filename: polargate-ai-pricing-json-api-openapi.yml
  format: yaml
  label: Polargate Pricing.json API
  slug: polargate-ai-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-pricing-json-api-openapi.yml
- filename: polargate-ai-products-json-api-openapi.yml
  format: yaml
  label: Polargate Products.json API
  slug: polargate-ai-products-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-products-json-api-openapi.yml
- filename: polargate-ai-services-json-api-openapi.yml
  format: yaml
  label: Polargate Services.json API
  slug: polargate-ai-services-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-services-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: polargate.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 24 22:34:52 2027 GMT
  host: polargate.ai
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
name: Polargate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polargate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Polargate
provider_slug: polargate-ai
slug: polargate-ai-domain-security
source_filename: polargate-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polargate.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:34:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: polargate.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polargate-ai/security/polargate-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software
- Engineering
- Artificial Intelligence
- Automation
---
