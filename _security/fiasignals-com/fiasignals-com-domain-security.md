---
api_specs:
- filename: fiasignals-com-a2a-audit-api-openapi.yml
  format: yaml
  label: Fia & Greed A2a Audit API
  slug: fiasignals-com-a2a-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-a2a-audit-api-openapi.yml
- filename: fiasignals-com-audit-api-openapi.yml
  format: yaml
  label: Fia & Greed Audit API
  slug: fiasignals-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-audit-api-openapi.yml
- filename: fiasignals-com-due-diligence-api-openapi.yml
  format: yaml
  label: Fia & Greed Due Diligence API
  slug: fiasignals-com-due-diligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-due-diligence-api-openapi.yml
- filename: fiasignals-com-gas-api-openapi.yml
  format: yaml
  label: Fia & Greed Gas API
  slug: fiasignals-com-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-gas-api-openapi.yml
- filename: fiasignals-com-healthz-api-openapi.yml
  format: yaml
  label: Fia & Greed Healthz API
  slug: fiasignals-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-healthz-api-openapi.yml
- filename: fiasignals-com-intelligence-x402-api-openapi.yml
  format: yaml
  label: Fia & Greed Intelligence (x402) API
  slug: fiasignals-com-intelligence-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-intelligence-x402-api-openapi.yml
- filename: fiasignals-com-research-api-openapi.yml
  format: yaml
  label: Fia & Greed Research API
  slug: fiasignals-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-research-api-openapi.yml
- filename: fiasignals-com-revenue-api-openapi.yml
  format: yaml
  label: Fia & Greed Revenue API
  slug: fiasignals-com-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-revenue-api-openapi.yml
- filename: fiasignals-com-risk-check-mvp-api-openapi.yml
  format: yaml
  label: Fia & Greed Risk Check Mvp API
  slug: fiasignals-com-risk-check-mvp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-risk-check-mvp-api-openapi.yml
- filename: fiasignals-com-yield-api-openapi.yml
  format: yaml
  label: Fia & Greed Yield API
  slug: fiasignals-com-yield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiasignals-com/openapi/fiasignals-com-yield-api-openapi.yml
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
  domain: fiasignals.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 12:41:13 2027 GMT
  host: fiasignals.com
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
- cert_expires: Mar 15 12:41:13 2027 GMT
  host: api.fiasignals.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fia & Greed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fia & Greed, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fia & Greed
provider_slug: fiasignals-com
slug: fiasignals-com-domain-security
source_filename: fiasignals-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fiasignals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 12:41:13 2027 GMT\n  hsts: false\n- host: api.fiasignals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 12:41:13 2027 GMT\n  hsts: null\ndomains:\n- domain: fiasignals.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fiasignals-com/security/fiasignals-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Cryptocurrency
- Artificial Intelligence
- Signals
- Trading
- Finance
- Company
---
