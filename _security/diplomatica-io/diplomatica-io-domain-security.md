---
api_specs:
- filename: diplomatica-io-business-days-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Business days API
  slug: diplomatica-io-business-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-business-days-api-openapi.yml
- filename: diplomatica-io-changes-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Changes API
  slug: diplomatica-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-changes-api-openapi.yml
- filename: diplomatica-io-comparisons-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Comparisons API
  slug: diplomatica-io-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-comparisons-api-openapi.yml
- filename: diplomatica-io-countries-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Countries API
  slug: diplomatica-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-countries-api-openapi.yml
- filename: diplomatica-io-fields-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Fields API
  slug: diplomatica-io-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-fields-api-openapi.yml
- filename: diplomatica-io-finance-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Finance API
  slug: diplomatica-io-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-finance-api-openapi.yml
- filename: diplomatica-io-food-and-agriculture-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Food and agriculture API
  slug: diplomatica-io-food-and-agriculture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-food-and-agriculture-api-openapi.yml
- filename: diplomatica-io-reference-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Reference API
  slug: diplomatica-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-reference-api-openapi.yml
- filename: diplomatica-io-security-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Security API
  slug: diplomatica-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-security-api-openapi.yml
- filename: diplomatica-io-travel-api-openapi.yml
  format: yaml
  label: Diplomatica Factbook Travel API
  slug: diplomatica-io-travel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diplomatica-io/openapi/diplomatica-io-travel-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: diplomatica.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 16:54:08 2027 GMT
  host: diplomatica.io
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
name: Diplomatica Factbook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Diplomatica Factbook, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Diplomatica Factbook
provider_slug: diplomatica-io
slug: diplomatica-io-domain-security
source_filename: diplomatica-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: diplomatica.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:54:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: diplomatica.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/diplomatica-io/security/diplomatica-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Country Data
- Open Data
- Reference Data
- Geography
- Demographics
- MCP
- JSON API
- AI Agents
---
