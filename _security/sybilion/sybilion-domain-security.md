---
api_specs:
- filename: sybilion-alerts-api-openapi.yml
  format: yaml
  label: Sybilion Alerts API
  slug: sybilion-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybilion/openapi/sybilion-alerts-api-openapi.yml
- filename: sybilion-categories-api-openapi.yml
  format: yaml
  label: Sybilion Categories API
  slug: sybilion-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybilion/openapi/sybilion-categories-api-openapi.yml
- filename: sybilion-drivers-api-openapi.yml
  format: yaml
  label: Sybilion Drivers API
  slug: sybilion-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybilion/openapi/sybilion-drivers-api-openapi.yml
- filename: sybilion-forecasts-api-openapi.yml
  format: yaml
  label: Sybilion Forecasts API
  slug: sybilion-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybilion/openapi/sybilion-forecasts-api-openapi.yml
- filename: sybilion-health-api-openapi.yml
  format: yaml
  label: Sybilion Health API
  slug: sybilion-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybilion/openapi/sybilion-health-api-openapi.yml
- filename: sybilion-jobs-api-openapi.yml
  format: yaml
  label: Sybilion Jobs API
  slug: sybilion-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybilion/openapi/sybilion-jobs-api-openapi.yml
- filename: sybilion-me-api-openapi.yml
  format: yaml
  label: Sybilion Me API
  slug: sybilion-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybilion/openapi/sybilion-me-api-openapi.yml
- filename: sybilion-regions-api-openapi.yml
  format: yaml
  label: Sybilion Regions API
  slug: sybilion-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybilion/openapi/sybilion-regions-api-openapi.yml
- filename: sybilion-usage-api-openapi.yml
  format: yaml
  label: Sybilion Usage API
  slug: sybilion-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sybilion/openapi/sybilion-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sybilion.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sybilion.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 13:49:48 2027 GMT
  host: www.sybilion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 10:28:20 2027 GMT
  host: sybilion.dev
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
- cert_expires: Mar  2 10:28:20 2027 GMT
  host: mcp.sybilion.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sybilion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sybilion, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sybilion
provider_slug: sybilion
slug: sybilion-domain-security
source_filename: sybilion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sybilion.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:49:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sybilion.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:28:20 2027 GMT\n  hsts: false\n- host: mcp.sybilion.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:28:20 2027 GMT\n  hsts: null\ndomains:\n- domain: sybilion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sybilion.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sybilion/security/sybilion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Industrial market intelligence
- Commodity price forecasting
- Economic Forecasting
- Time-series forecasting
- Procurement
- Supply Chain Risk
- Trading Analytics
- AI decision support
- MCP
- Agent-Native
- Causal Inference
- Anomaly Detection
---
