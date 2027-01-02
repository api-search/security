---
api_specs:
- filename: spicyapi-com-agent-tools-api-openapi.yml
  format: yaml
  label: spicyapi-com Agent tools API
  slug: spicyapi-com-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-agent-tools-api-openapi.yml
- filename: spicyapi-com-audio-api-openapi.yml
  format: yaml
  label: spicyapi-com Audio API
  slug: spicyapi-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-audio-api-openapi.yml
- filename: spicyapi-com-characters-api-openapi.yml
  format: yaml
  label: spicyapi-com Characters API
  slug: spicyapi-com-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-characters-api-openapi.yml
- filename: spicyapi-com-core-api-openapi.yml
  format: yaml
  label: spicyapi-com Core API
  slug: spicyapi-com-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-core-api-openapi.yml
- filename: spicyapi-com-default-api-openapi.yml
  format: yaml
  label: spicyapi-com Default API
  slug: spicyapi-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-default-api-openapi.yml
- filename: spicyapi-com-embeddings-api-openapi.yml
  format: yaml
  label: spicyapi-com Embeddings API
  slug: spicyapi-com-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-embeddings-api-openapi.yml
- filename: spicyapi-com-guarded-api-openapi.yml
  format: yaml
  label: spicyapi-com Guarded API
  slug: spicyapi-com-guarded-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-guarded-api-openapi.yml
- filename: spicyapi-com-images-api-openapi.yml
  format: yaml
  label: spicyapi-com Images API
  slug: spicyapi-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-images-api-openapi.yml
- filename: spicyapi-com-live-calls-api-openapi.yml
  format: yaml
  label: spicyapi-com Live calls API
  slug: spicyapi-com-live-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-live-calls-api-openapi.yml
- filename: spicyapi-com-moderation-api-openapi.yml
  format: yaml
  label: spicyapi-com Moderation API
  slug: spicyapi-com-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-moderation-api-openapi.yml
- filename: spicyapi-com-video-api-openapi.yml
  format: yaml
  label: spicyapi-com Video API
  slug: spicyapi-com-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-video-api-openapi.yml
- filename: spicyapi-com-chat-completions-api-openapi.yml
  format: yaml
  label: spicyapi-com Chat Completions API
  slug: spicyapi-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-chat-completions-api-openapi.yml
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
  domain: spicyapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 07:38:14 2027 GMT
  host: spicyapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 02:05:35 2027 GMT
  host: www.spicyapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 08:06:56 2027 GMT
  host: api.spicyapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: spicyapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for spicyapi-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: spicyapi-com
provider_slug: spicyapi-com
slug: spicyapi-com-domain-security
source_filename: spicyapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spicyapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 07:38:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.spicyapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 02:05:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.spicyapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:06:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spicyapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spicyapi-com/security/spicyapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Adult
- Image Generation
- Video Generation
- Voice
---
