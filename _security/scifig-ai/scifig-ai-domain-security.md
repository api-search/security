---
api_specs:
- filename: scifig-ai-capabilities-api-openapi.yml
  format: yaml
  label: SciFig Capabilities API
  slug: scifig-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-capabilities-api-openapi.yml
- filename: scifig-ai-charts-api-openapi.yml
  format: yaml
  label: SciFig Charts API
  slug: scifig-ai-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-charts-api-openapi.yml
- filename: scifig-ai-credits-api-openapi.yml
  format: yaml
  label: SciFig Credits API
  slug: scifig-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-credits-api-openapi.yml
- filename: scifig-ai-files-api-openapi.yml
  format: yaml
  label: SciFig Files API
  slug: scifig-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-files-api-openapi.yml
- filename: scifig-ai-flowcharts-api-openapi.yml
  format: yaml
  label: SciFig Flowcharts API
  slug: scifig-ai-flowcharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-flowcharts-api-openapi.yml
- filename: scifig-ai-images-api-openapi.yml
  format: yaml
  label: SciFig Images API
  slug: scifig-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-images-api-openapi.yml
- filename: scifig-ai-jobs-api-openapi.yml
  format: yaml
  label: SciFig Jobs API
  slug: scifig-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-jobs-api-openapi.yml
- filename: scifig-ai-openapi-json-api-openapi.yml
  format: yaml
  label: SciFig Openapi.json API
  slug: scifig-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-openapi-json-api-openapi.yml
- filename: scifig-ai-openapi-yaml-api-openapi.yml
  format: yaml
  label: SciFig Openapi.yaml API
  slug: scifig-ai-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-openapi-yaml-api-openapi.yml
- filename: scifig-ai-pricing-api-openapi.yml
  format: yaml
  label: SciFig Pricing API
  slug: scifig-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-pricing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scifig.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 10 19:14:51 2027 GMT
  host: scifig.ai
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
name: SciFig Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SciFig, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SciFig
provider_slug: scifig-ai
slug: scifig-ai-domain-security
source_filename: scifig-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scifig.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:14:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scifig.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scifig-ai/security/scifig-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Scientific Figures
- Image Generation
- Software-as-a-Service
- Company
---
