---
api_specs:
- filename: stork-ai-live-avatars-api-openapi.yml
  format: yaml
  label: Stork.AI Live Avatars API
  slug: stork-ai-live-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-live-avatars-api-openapi.yml
- filename: stork-ai-singing-video-api-openapi.yml
  format: yaml
  label: Stork.AI Singing Video API
  slug: stork-ai-singing-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-singing-video-api-openapi.yml
- filename: stork-ai-speech-api-openapi.yml
  format: yaml
  label: Stork.AI Speech API
  slug: stork-ai-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-speech-api-openapi.yml
- filename: stork-ai-talking-photo-api-openapi.yml
  format: yaml
  label: Stork.AI Talking Photo API
  slug: stork-ai-talking-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-talking-photo-api-openapi.yml
- filename: stork-ai-uploads-api-openapi.yml
  format: yaml
  label: Stork.AI Uploads API
  slug: stork-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-uploads-api-openapi.yml
- filename: stork-ai-voices-api-openapi.yml
  format: yaml
  label: Stork.AI Voices API
  slug: stork-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-voices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stork.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 04:58:36 2027 GMT
  host: stork.ai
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
name: Stork.AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stork.AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stork.AI
provider_slug: stork-ai
slug: stork-ai-domain-security
source_filename: stork-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stork.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 04:58:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: stork.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stork-ai/security/stork-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Video Generation
- Text-to-Speech
- Talking Avatars
- MCP
- Web Search
- Developer Tools
---
