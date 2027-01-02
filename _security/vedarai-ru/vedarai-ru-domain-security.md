---
api_specs:
- filename: vedarai-ru-a2a-api-openapi.yml
  format: yaml
  label: Ведар A2a API
  slug: vedarai-ru-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-a2a-api-openapi.yml
- filename: vedarai-ru-catalog-api-openapi.yml
  format: yaml
  label: Ведар Catalog API
  slug: vedarai-ru-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-catalog-api-openapi.yml
- filename: vedarai-ru-discovery-api-openapi.yml
  format: yaml
  label: Ведар Discovery API
  slug: vedarai-ru-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-discovery-api-openapi.yml
- filename: vedarai-ru-mcp-api-openapi.yml
  format: yaml
  label: Ведар MCP API
  slug: vedarai-ru-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-mcp-api-openapi.yml
- filename: vedarai-ru-places-api-openapi.yml
  format: yaml
  label: Ведар Places API
  slug: vedarai-ru-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-places-api-openapi.yml
- filename: vedarai-ru-safety-api-openapi.yml
  format: yaml
  label: Ведар Safety API
  slug: vedarai-ru-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-safety-api-openapi.yml
- filename: vedarai-ru-tours-api-openapi.yml
  format: yaml
  label: Ведар Tours API
  slug: vedarai-ru-tours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-tours-api-openapi.yml
- filename: vedarai-ru-weather-api-openapi.yml
  format: yaml
  label: Ведар Weather API
  slug: vedarai-ru-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: vedarai.ru
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 09:43:26 2027 GMT
  host: vedarai.ru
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
name: Ведар Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ведар, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Ведар
provider_slug: vedarai-ru
slug: vedarai-ru-domain-security
source_filename: vedarai-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vedarai.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 09:43:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vedarai.ru\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vedarai-ru/security/vedarai-ru-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Tours
- SOS
- Kamchatka
---
