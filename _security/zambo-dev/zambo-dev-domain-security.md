---
api_specs:
- filename: zambo-dev-discovery-api-openapi.yml
  format: yaml
  label: zambo-dev Discovery API
  slug: zambo-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-discovery-api-openapi.yml
- filename: zambo-dev-geo-api-openapi.yml
  format: yaml
  label: zambo-dev GEO API
  slug: zambo-dev-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-geo-api-openapi.yml
- filename: zambo-dev-handover-api-openapi.yml
  format: yaml
  label: zambo-dev Handover API
  slug: zambo-dev-handover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-handover-api-openapi.yml
- filename: zambo-dev-provibecode-api-openapi.yml
  format: yaml
  label: zambo-dev Provibe Code API
  slug: zambo-dev-provibecode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-provibecode-api-openapi.yml
- filename: zambo-dev-today-api-openapi.yml
  format: yaml
  label: zambo-dev Today API
  slug: zambo-dev-today-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-today-api-openapi.yml
- filename: zambo-dev-universal-api-openapi.yml
  format: yaml
  label: zambo-dev Universal API
  slug: zambo-dev-universal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-universal-api-openapi.yml
- filename: zambo-dev-zambo-api-openapi.yml
  format: yaml
  label: zambo-dev Zambo API
  slug: zambo-dev-zambo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-zambo-api-openapi.yml
- filename: zambo-dev-zambot-api-openapi.yml
  format: yaml
  label: zambo-dev ZAMBOT API
  slug: zambo-dev-zambot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-zambot-api-openapi.yml
- filename: zambo-dev-zambro-api-openapi.yml
  format: yaml
  label: zambo-dev ZAMBRO API
  slug: zambo-dev-zambro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-zambro-api-openapi.yml
- filename: zambo-dev-capabilities-api-openapi.yml
  format: yaml
  label: Zambo Capabilities API
  slug: zambo-dev-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-capabilities-api-openapi.yml
- filename: zambo-dev-day-pass-api-openapi.yml
  format: yaml
  label: Zambo Day Pass API
  slug: zambo-dev-day-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zambo-dev/openapi/zambo-dev-day-pass-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zambo.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 15 06:51:51 2027 GMT
  host: zambo.dev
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
name: Zambo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zambo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zambo
provider_slug: zambo-dev
slug: zambo-dev-domain-security
source_filename: zambo-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zambo.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 06:51:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zambo.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zambo-dev/security/zambo-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- MCP
- Platform
- AI Tools
- Verifiable Receipts
- Cross‑AI Continuity
---
