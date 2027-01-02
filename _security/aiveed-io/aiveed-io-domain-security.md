---
api_specs:
- filename: aiveed-io-auth-api-openapi.yml
  format: yaml
  label: AIVeed Auth API
  slug: aiveed-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-auth-api-openapi.yml
- filename: aiveed-io-batch-api-openapi.yml
  format: yaml
  label: AIVeed Batch API
  slug: aiveed-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-batch-api-openapi.yml
- filename: aiveed-io-credits-api-openapi.yml
  format: yaml
  label: AIVeed Credits API
  slug: aiveed-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-credits-api-openapi.yml
- filename: aiveed-io-discovery-api-openapi.yml
  format: yaml
  label: AIVeed Discovery API
  slug: aiveed-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-discovery-api-openapi.yml
- filename: aiveed-io-docs-api-openapi.yml
  format: yaml
  label: AIVeed Docs API
  slug: aiveed-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-docs-api-openapi.yml
- filename: aiveed-io-generation-api-openapi.yml
  format: yaml
  label: AIVeed Generation API
  slug: aiveed-io-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-generation-api-openapi.yml
- filename: aiveed-io-jobs-api-openapi.yml
  format: yaml
  label: AIVeed Jobs API
  slug: aiveed-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-jobs-api-openapi.yml
- filename: aiveed-io-library-api-openapi.yml
  format: yaml
  label: AIVeed Library API
  slug: aiveed-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-library-api-openapi.yml
- filename: aiveed-io-system-api-openapi.yml
  format: yaml
  label: AIVeed System API
  slug: aiveed-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-system-api-openapi.yml
- filename: aiveed-io-uploads-api-openapi.yml
  format: yaml
  label: AIVeed Uploads API
  slug: aiveed-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-uploads-api-openapi.yml
- filename: aiveed-io-usage-api-openapi.yml
  format: yaml
  label: AIVeed Usage API
  slug: aiveed-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-usage-api-openapi.yml
- filename: aiveed-io-webhooks-api-openapi.yml
  format: yaml
  label: AIVeed Webhooks API
  slug: aiveed-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-webhooks-api-openapi.yml
- filename: aiveed-io-realtime-api-openapi.yml
  format: yaml
  label: AIVeed Realtime API
  slug: aiveed-io-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-realtime-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aiveed.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 19 16:06:24 2027 GMT
  host: aiveed.io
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
name: AIVeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIVeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AIVeed
provider_slug: aiveed-io
slug: aiveed-io-domain-security
source_filename: aiveed-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiveed.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:06:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aiveed.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiveed-io/security/aiveed-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- Audio Generation
- Generative AI
- Media
- MCP
- Webhook
---
