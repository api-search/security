---
api_specs:
- filename: silurian-cyclones-api-openapi.yml
  format: yaml
  label: Silurian AI Cyclones API
  slug: silurian-cyclones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-cyclones-api-openapi.yml
- filename: silurian-forecast-api-openapi.yml
  format: yaml
  label: Silurian AI Forecast API
  slug: silurian-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-forecast-api-openapi.yml
- filename: silurian-health-api-openapi.yml
  format: yaml
  label: Silurian AI Health API
  slug: silurian-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-health-api-openapi.yml
- filename: silurian-past-api-openapi.yml
  format: yaml
  label: Silurian AI Past API
  slug: silurian-past-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-past-api-openapi.yml
- filename: silurian-portfolios-api-openapi.yml
  format: yaml
  label: Silurian AI Portfolios API
  slug: silurian-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-portfolios-api-openapi.yml
- filename: silurian-silurian-api-api-openapi.yml
  format: yaml
  label: Silurian AI Silurian API² API
  slug: silurian-silurian-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-silurian-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: silurian.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 24 09:33:25 2027 GMT
  host: silurian.ai
  hsts: false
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
name: Silurian AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Silurian AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Silurian AI
provider_slug: silurian
slug: silurian-domain-security
source_filename: silurian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: silurian.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 09:33:25 2027 GMT\n  hsts: false\ndomains:\n- domain: silurian.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/silurian/security/silurian-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Weather
- Forecasting
- Artificial Intelligence
- Foundation Models
- Climate
- Energy
- Tropical Cyclones
---
