---
api_specs:
- filename: fetchx-ai-batches-api-openapi.yml
  format: yaml
  label: FetchX Batches API
  slug: fetchx-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-batches-api-openapi.yml
- filename: fetchx-ai-browser-sessions-api-openapi.yml
  format: yaml
  label: FetchX Browser sessions API
  slug: fetchx-ai-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-browser-sessions-api-openapi.yml
- filename: fetchx-ai-captchas-api-openapi.yml
  format: yaml
  label: FetchX Captchas API
  slug: fetchx-ai-captchas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-captchas-api-openapi.yml
- filename: fetchx-ai-feedback-api-openapi.yml
  format: yaml
  label: FetchX Feedback API
  slug: fetchx-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-feedback-api-openapi.yml
- filename: fetchx-ai-fetch-api-openapi.yml
  format: yaml
  label: FetchX Fetch API
  slug: fetchx-ai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-fetch-api-openapi.yml
- filename: fetchx-ai-logins-api-openapi.yml
  format: yaml
  label: FetchX Logins API
  slug: fetchx-ai-logins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-logins-api-openapi.yml
- filename: fetchx-ai-service-api-openapi.yml
  format: yaml
  label: FetchX Service API
  slug: fetchx-ai-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-service-api-openapi.yml
- filename: fetchx-ai-usage-api-openapi.yml
  format: yaml
  label: FetchX Usage API
  slug: fetchx-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fetchx.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 07:08:45 2027 GMT
  host: fetchx.ai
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
name: FetchX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FetchX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: FetchX
provider_slug: fetchx-ai
slug: fetchx-ai-domain-security
source_filename: fetchx-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fetchx.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:08:45 2027 GMT\n  hsts: false\ndomains:\n- domain: fetchx.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fetchx-ai/security/fetchx-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Web Scraping
- Artificial Intelligence
- Data
---
