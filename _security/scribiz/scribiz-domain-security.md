---
api_specs:
- filename: scribiz-account-api-openapi.yml
  format: yaml
  label: Scribiz Account API
  slug: scribiz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribiz/openapi/scribiz-account-api-openapi.yml
- filename: scribiz-auth-api-openapi.yml
  format: yaml
  label: Scribiz Auth API
  slug: scribiz-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribiz/openapi/scribiz-auth-api-openapi.yml
- filename: scribiz-billing-api-openapi.yml
  format: yaml
  label: Scribiz Billing API
  slug: scribiz-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribiz/openapi/scribiz-billing-api-openapi.yml
- filename: scribiz-gemini-proxy-api-openapi.yml
  format: yaml
  label: Scribiz Gemini proxy API
  slug: scribiz-gemini-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribiz/openapi/scribiz-gemini-proxy-api-openapi.yml
- filename: scribiz-jobs-api-openapi.yml
  format: yaml
  label: Scribiz Jobs API
  slug: scribiz-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribiz/openapi/scribiz-jobs-api-openapi.yml
- filename: scribiz-mcp-api-openapi.yml
  format: yaml
  label: Scribiz MCP API
  slug: scribiz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribiz/openapi/scribiz-mcp-api-openapi.yml
- filename: scribiz-service-api-openapi.yml
  format: yaml
  label: Scribiz Service API
  slug: scribiz-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribiz/openapi/scribiz-service-api-openapi.yml
- filename: scribiz-uploads-api-openapi.yml
  format: yaml
  label: Scribiz Uploads API
  slug: scribiz-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribiz/openapi/scribiz-uploads-api-openapi.yml
- filename: scribiz-youtube-captions-api-openapi.yml
  format: yaml
  label: Scribiz YouTube captions API
  slug: scribiz-youtube-captions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribiz/openapi/scribiz-youtube-captions-api-openapi.yml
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
  domain: scribiz.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 00:12:33 2027 GMT
  host: scribiz.com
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
name: Scribiz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scribiz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Scribiz
provider_slug: scribiz
slug: scribiz-domain-security
source_filename: scribiz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scribiz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:12:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scribiz.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scribiz/security/scribiz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transcript
- Video
- Audio
- Subtitle
- Summarizer
- OCR
- Mac App
---
