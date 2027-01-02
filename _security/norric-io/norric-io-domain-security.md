---
api_specs:
- filename: norric-io-health-api-openapi.yml
  format: yaml
  label: Norric Health API
  slug: norric-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-health-api-openapi.yml
- filename: norric-io-intelligence-rest-api-openapi.yml
  format: yaml
  label: Norric Intelligence REST API
  slug: norric-io-intelligence-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-intelligence-rest-api-openapi.yml
- filename: norric-io-mcp-api-openapi.yml
  format: yaml
  label: Norric MCP API
  slug: norric-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-mcp-api-openapi.yml
- filename: norric-io-paid-danish-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Danish company intelligence API
  slug: norric-io-paid-danish-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-danish-company-intelligence-api-openapi.yml
- filename: norric-io-paid-estonian-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Estonian company intelligence API
  slug: norric-io-paid-estonian-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-estonian-company-intelligence-api-openapi.yml
- filename: norric-io-paid-finnish-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Finnish company intelligence API
  slug: norric-io-paid-finnish-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-finnish-company-intelligence-api-openapi.yml
- filename: norric-io-paid-french-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid French company intelligence API
  slug: norric-io-paid-french-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-french-company-intelligence-api-openapi.yml
- filename: norric-io-paid-norwegian-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Norwegian company intelligence API
  slug: norric-io-paid-norwegian-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-norwegian-company-intelligence-api-openapi.yml
- filename: norric-io-paid-swedish-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Swedish company intelligence API
  slug: norric-io-paid-swedish-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-swedish-company-intelligence-api-openapi.yml
- filename: norric-io-service-api-openapi.yml
  format: yaml
  label: Norric Service API
  slug: norric-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-service-api-openapi.yml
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
  domain: norric.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 16 21:57:19 2027 GMT
  host: norric.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 07:51:06 2027 GMT
  host: mcp.norric.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Norric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Norric, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Norric
provider_slug: norric-io
slug: norric-io-domain-security
source_filename: norric-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: norric.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 21:57:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.norric.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:51:06 2027 GMT\n  hsts: null\ndomains:\n- domain: norric.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/norric-io/security/norric-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- EU
- Artificial Intelligence
- Registers
---
