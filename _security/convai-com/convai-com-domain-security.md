---
api_specs:
- filename: convai-com-characters-api-openapi.yml
  format: yaml
  label: Convai Characters API
  slug: convai-com-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-characters-api-openapi.yml
- filename: convai-com-chat-history-api-openapi.yml
  format: yaml
  label: Convai Chat History API
  slug: convai-com-chat-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-chat-history-api-openapi.yml
- filename: convai-com-custom-llm-api-openapi.yml
  format: yaml
  label: Convai Custom LLM API
  slug: convai-com-custom-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-custom-llm-api-openapi.yml
- filename: convai-com-evaluation-api-openapi.yml
  format: yaml
  label: Convai Evaluation API
  slug: convai-com-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-evaluation-api-openapi.yml
- filename: convai-com-interaction-api-openapi.yml
  format: yaml
  label: Convai Interaction API
  slug: convai-com-interaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-interaction-api-openapi.yml
- filename: convai-com-knowledge-bank-api-openapi.yml
  format: yaml
  label: Convai Knowledge Bank API
  slug: convai-com-knowledge-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-knowledge-bank-api-openapi.yml
- filename: convai-com-narrative-api-openapi.yml
  format: yaml
  label: Convai Narrative API
  slug: convai-com-narrative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-narrative-api-openapi.yml
- filename: convai-com-streaming-api-openapi.yml
  format: yaml
  label: Convai Streaming API
  slug: convai-com-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-streaming-api-openapi.yml
- filename: convai-com-tts-api-openapi.yml
  format: yaml
  label: Convai TTS API
  slug: convai-com-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-tts-api-openapi.yml
- filename: convai-com-app-api-openapi.yml
  format: yaml
  label: Convai App API
  slug: convai-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-app-api-openapi.yml
- filename: convai-com-disconnect-api-openapi.yml
  format: yaml
  label: Convai Disconnect API
  slug: convai-com-disconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-disconnect-api-openapi.yml
- filename: convai-com-healthz-api-openapi.yml
  format: yaml
  label: Convai Healthz API
  slug: convai-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-healthz-api-openapi.yml
- filename: convai-com-latency-api-openapi.yml
  format: yaml
  label: Convai Latency API
  slug: convai-com-latency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-latency-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: convai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 13:38:23 2027 GMT
  host: www.convai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 13:38:23 2027 GMT
  host: convai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 14:36:46 2027 GMT
  host: docs.convai.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Convai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Convai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Convai
provider_slug: convai-com
slug: convai-com-domain-security
source_filename: convai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.convai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:38:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: convai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:38:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.convai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 14:36:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: convai.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/convai-com/security/convai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Conversational AI
- Characters
- NPCs
- Virtual Worlds
- Games
- Avatars
- Speech
- Text-to-Speech
- WebRTC
---
