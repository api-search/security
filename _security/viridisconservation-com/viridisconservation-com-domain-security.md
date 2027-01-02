---
api_specs:
- filename: viridisconservation-com-adoption-api-openapi.yml
  format: yaml
  label: viridisconservation-com Adoption API
  slug: viridisconservation-com-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-adoption-api-openapi.yml
- filename: viridisconservation-com-agents-api-openapi.yml
  format: yaml
  label: viridisconservation-com Agents API
  slug: viridisconservation-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-agents-api-openapi.yml
- filename: viridisconservation-com-climate-api-openapi.yml
  format: yaml
  label: viridisconservation-com Climate API
  slug: viridisconservation-com-climate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-climate-api-openapi.yml
- filename: viridisconservation-com-climate-compliance-api-openapi.yml
  format: yaml
  label: viridisconservation-com Climate Compliance API
  slug: viridisconservation-com-climate-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-climate-compliance-api-openapi.yml
- filename: viridisconservation-com-conservation-api-openapi.yml
  format: yaml
  label: viridisconservation-com Conservation API
  slug: viridisconservation-com-conservation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-conservation-api-openapi.yml
- filename: viridisconservation-com-construction-api-openapi.yml
  format: yaml
  label: viridisconservation-com Construction API
  slug: viridisconservation-com-construction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-construction-api-openapi.yml
- filename: viridisconservation-com-csrd-api-openapi.yml
  format: yaml
  label: viridisconservation-com Csrd API
  slug: viridisconservation-com-csrd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-csrd-api-openapi.yml
- filename: viridisconservation-com-ghg-api-openapi.yml
  format: yaml
  label: viridisconservation-com Ghg API
  slug: viridisconservation-com-ghg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-ghg-api-openapi.yml
- filename: viridisconservation-com-routing-api-openapi.yml
  format: yaml
  label: viridisconservation-com Routing API
  slug: viridisconservation-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-routing-api-openapi.yml
- filename: viridisconservation-com-security-api-openapi.yml
  format: yaml
  label: viridisconservation-com Security API
  slug: viridisconservation-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-security-api-openapi.yml
- filename: viridisconservation-com-security-preflight-api-openapi.yml
  format: yaml
  label: viridisconservation-com Security Preflight API
  slug: viridisconservation-com-security-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-security-preflight-api-openapi.yml
- filename: viridisconservation-com-tax-credit-api-openapi.yml
  format: yaml
  label: viridisconservation-com Tax Credit API
  slug: viridisconservation-com-tax-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viridisconservation-com/openapi/viridisconservation-com-tax-credit-api-openapi.yml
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
  domain: viridisconservation.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 18:25:10 2027 GMT
  host: viridisconservation.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 00:30:01 2027 GMT
  host: mcp.viridisconservation.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: viridisconservation-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for viridisconservation-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: viridisconservation-com
provider_slug: viridisconservation-com
slug: viridisconservation-com-domain-security
source_filename: viridisconservation-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: viridisconservation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:25:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.viridisconservation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:30:01 2027 GMT\n  hsts: false\ndomains:\n- domain: viridisconservation.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/viridisconservation-com/security/viridisconservation-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Conservation
- Environment
- Data
- Software-as-a-Service
---
