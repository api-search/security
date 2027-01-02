---
api_specs:
- filename: hubris-pw-audio-api-openapi.yml
  format: yaml
  label: Hubris Audio API
  slug: hubris-pw-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-audio-api-openapi.yml
- filename: hubris-pw-decisions-api-openapi.yml
  format: yaml
  label: Hubris Decisions API
  slug: hubris-pw-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-decisions-api-openapi.yml
- filename: hubris-pw-embeddings-api-openapi.yml
  format: yaml
  label: Hubris Embeddings API
  slug: hubris-pw-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-embeddings-api-openapi.yml
- filename: hubris-pw-images-api-openapi.yml
  format: yaml
  label: Hubris Images API
  slug: hubris-pw-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-images-api-openapi.yml
- filename: hubris-pw-integrations-api-openapi.yml
  format: yaml
  label: Hubris Integrations API
  slug: hubris-pw-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-integrations-api-openapi.yml
- filename: hubris-pw-management-api-openapi.yml
  format: yaml
  label: Hubris Management API
  slug: hubris-pw-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-management-api-openapi.yml
- filename: hubris-pw-messages-api-openapi.yml
  format: yaml
  label: Hubris Messages API
  slug: hubris-pw-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-messages-api-openapi.yml
- filename: hubris-pw-metrics-api-openapi.yml
  format: yaml
  label: Hubris Metrics API
  slug: hubris-pw-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-metrics-api-openapi.yml
- filename: hubris-pw-models-api-openapi.yml
  format: yaml
  label: Hubris Models API
  slug: hubris-pw-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-models-api-openapi.yml
- filename: hubris-pw-rerank-api-openapi.yml
  format: yaml
  label: Hubris Rerank API
  slug: hubris-pw-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-rerank-api-openapi.yml
- filename: hubris-pw-responses-api-openapi.yml
  format: yaml
  label: Hubris Responses API
  slug: hubris-pw-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-responses-api-openapi.yml
- filename: hubris-pw-usage-api-openapi.yml
  format: yaml
  label: Hubris Usage API
  slug: hubris-pw-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-usage-api-openapi.yml
- filename: hubris-pw-videos-api-openapi.yml
  format: yaml
  label: Hubris Videos API
  slug: hubris-pw-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-videos-api-openapi.yml
- filename: hubris-pw-chat-completions-api-openapi.yml
  format: yaml
  label: Hubris Chat Completions API
  slug: hubris-pw-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubris-pw/openapi/hubris-pw-chat-completions-api-openapi.yml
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
  domain: hubris.pw
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 19:02:28 2027 GMT
  host: hubris.pw
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 19:02:28 2027 GMT
  host: api.hubris.pw
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hubris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hubris, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hubris
provider_slug: hubris-pw
slug: hubris-pw-domain-security
source_filename: hubris-pw-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hubris.pw\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:02:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hubris.pw\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:02:28 2027 GMT\n  hsts: null\ndomains:\n- domain: hubris.pw\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hubris-pw/security/hubris-pw-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Gateways
- Models
- OpenAI-Compatible
- Russian
---
