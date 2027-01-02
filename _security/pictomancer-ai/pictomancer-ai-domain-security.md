---
api_specs:
- filename: pictomancer-ai-analyze-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Analyze API
  slug: pictomancer-ai-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-analyze-api-openapi.yml
- filename: pictomancer-ai-compress-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Compress API
  slug: pictomancer-ai-compress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-compress-api-openapi.yml
- filename: pictomancer-ai-convert-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Convert API
  slug: pictomancer-ai-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-convert-api-openapi.yml
- filename: pictomancer-ai-crop-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Crop API
  slug: pictomancer-ai-crop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-crop-api-openapi.yml
- filename: pictomancer-ai-estimate-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Estimate API
  slug: pictomancer-ai-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-estimate-api-openapi.yml
- filename: pictomancer-ai-info-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Info API
  slug: pictomancer-ai-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-info-api-openapi.yml
- filename: pictomancer-ai-optimize-for-vision-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Optimize For Vision API
  slug: pictomancer-ai-optimize-for-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-optimize-for-vision-api-openapi.yml
- filename: pictomancer-ai-optimize-generated-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Optimize Generated API
  slug: pictomancer-ai-optimize-generated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-optimize-generated-api-openapi.yml
- filename: pictomancer-ai-pipeline-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Pipeline API
  slug: pictomancer-ai-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-pipeline-api-openapi.yml
- filename: pictomancer-ai-resize-api-openapi.yml
  format: yaml
  label: Pictomancer.ai Resize API
  slug: pictomancer-ai-resize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pictomancer-ai/openapi/pictomancer-ai-resize-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pictomancer.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 03:45:48 2027 GMT
  host: pictomancer.ai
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
- cert_expires: Feb 18 12:26:57 2027 GMT
  host: api.pictomancer.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pictomancer.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pictomancer.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Pictomancer.ai
provider_slug: pictomancer-ai
slug: pictomancer-ai-domain-security
source_filename: pictomancer-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pictomancer.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:45:48 2027 GMT\n  hsts: false\n- host: api.pictomancer.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 12:26:57 2027 GMT\n  hsts: null\ndomains:\n- domain: pictomancer.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pictomancer-ai/security/pictomancer-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Image
- Image Optimization
- Image Processing
- Media
- Agents
- MCP
- A2A
- x402
- Micropayments
- Developer Tools
---
