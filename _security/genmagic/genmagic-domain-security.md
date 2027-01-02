---
api_specs:
- filename: genmagic-agent-api-openapi.yml
  format: yaml
  label: GenMagic Agent API
  slug: genmagic-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-agent-api-openapi.yml
- filename: genmagic-audio-api-openapi.yml
  format: yaml
  label: GenMagic Audio API
  slug: genmagic-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-audio-api-openapi.yml
- filename: genmagic-benchmarks-api-openapi.yml
  format: yaml
  label: GenMagic Benchmarks API
  slug: genmagic-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-benchmarks-api-openapi.yml
- filename: genmagic-images-api-openapi.yml
  format: yaml
  label: GenMagic Images API
  slug: genmagic-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-images-api-openapi.yml
- filename: genmagic-models-api-openapi.yml
  format: yaml
  label: GenMagic Models API
  slug: genmagic-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-models-api-openapi.yml
- filename: genmagic-text-api-openapi.yml
  format: yaml
  label: GenMagic Text API
  slug: genmagic-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-text-api-openapi.yml
- filename: genmagic-usage-api-openapi.yml
  format: yaml
  label: GenMagic Usage API
  slug: genmagic-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-usage-api-openapi.yml
- filename: genmagic-videos-api-openapi.yml
  format: yaml
  label: GenMagic Videos API
  slug: genmagic-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-videos-api-openapi.yml
- filename: genmagic-billing-api-openapi.yml
  format: yaml
  label: GenMagic Billing API
  slug: genmagic-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-billing-api-openapi.yml
- filename: genmagic-chat-completions-api-openapi.yml
  format: yaml
  label: GenMagic Chat Completions API
  slug: genmagic-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-chat-completions-api-openapi.yml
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
  domain: genmagic.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 13 02:24:25 2027 GMT
  host: genmagic.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GenMagic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GenMagic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: GenMagic
provider_slug: genmagic
slug: genmagic-domain-security
source_filename: genmagic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genmagic.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:24:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: genmagic.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genmagic/security/genmagic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- Media
- Subscription
- Pay-as-you-go
- OpenAI-Compatible
- MCP
---
