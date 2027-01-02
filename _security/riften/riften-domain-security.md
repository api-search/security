---
api_specs:
- filename: riften-all-sites-api-openapi.yml
  format: yaml
  label: Riften All Sites API
  slug: riften-all-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-all-sites-api-openapi.yml
- filename: riften-campuses-api-openapi.yml
  format: yaml
  label: Riften Campuses API
  slug: riften-campuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-campuses-api-openapi.yml
- filename: riften-data-api-openapi.yml
  format: yaml
  label: Riften Data API
  slug: riften-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-data-api-openapi.yml
- filename: riften-equities-api-openapi.yml
  format: yaml
  label: Riften Equities API
  slug: riften-equities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-equities-api-openapi.yml
- filename: riften-geospatial-api-openapi.yml
  format: yaml
  label: Riften Geospatial API
  slug: riften-geospatial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-geospatial-api-openapi.yml
- filename: riften-grid-generation-api-openapi.yml
  format: yaml
  label: Riften Grid & Generation API
  slug: riften-grid-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-grid-generation-api-openapi.yml
- filename: riften-grid-pricing-api-openapi.yml
  format: yaml
  label: Riften Grid & Pricing API
  slug: riften-grid-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-grid-pricing-api-openapi.yml
- filename: riften-mcp-api-openapi.yml
  format: yaml
  label: Riften MCP API
  slug: riften-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-mcp-api-openapi.yml
- filename: riften-metadata-discovery-api-openapi.yml
  format: yaml
  label: Riften Metadata & Discovery API
  slug: riften-metadata-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-metadata-discovery-api-openapi.yml
- filename: riften-permitting-regulatory-api-openapi.yml
  format: yaml
  label: Riften Permitting & Regulatory API
  slug: riften-permitting-regulatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-permitting-regulatory-api-openapi.yml
- filename: riften-satellite-signals-api-openapi.yml
  format: yaml
  label: Riften Satellite Signals API
  slug: riften-satellite-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riften/openapi/riften-satellite-signals-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: riften.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 04:30:48 2027 GMT
  host: riften.ai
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
name: Riften Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Riften, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Riften
provider_slug: riften
slug: riften-domain-security
source_filename: riften-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: riften.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 04:30:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: riften.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/riften/security/riften-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Language Models
- Research
- Data Center
- Infrastructure Data
- Geospatial
- MCP
---
