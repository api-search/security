---
api_specs:
- filename: api7-a2a-api-openapi.yml
  format: yaml
  label: API7.ai A2A API
  slug: api7-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-a2a-api-openapi.yml
- filename: api7-anything-api-openapi.yml
  format: yaml
  label: API7.ai Anything API
  slug: api7-anything-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-anything-api-openapi.yml
- filename: api7-api7-ai-api-api-openapi.yml
  format: yaml
  label: API7.ai API7.ai API
  slug: api7-api7-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-api7-ai-api-api-openapi.yml
- filename: api7-apisix-api-openapi.yml
  format: yaml
  label: API7.ai Apisix API
  slug: api7-apisix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-apisix-api-openapi.yml
- filename: api7-audio-api-openapi.yml
  format: yaml
  label: API7.ai Audio API
  slug: api7-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-audio-api-openapi.yml
- filename: api7-debug-api-openapi.yml
  format: yaml
  label: API7.ai Debug API
  slug: api7-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-debug-api-openapi.yml
- filename: api7-fine-tuning-api-openapi.yml
  format: yaml
  label: API7.ai Fine Tuning API
  slug: api7-fine-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-fine-tuning-api-openapi.yml
- filename: api7-get-api-openapi.yml
  format: yaml
  label: API7.ai Get API
  slug: api7-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-get-api-openapi.yml
- filename: api7-images-api-openapi.yml
  format: yaml
  label: API7.ai Images API
  slug: api7-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-images-api-openapi.yml
- filename: api7-livez-api-openapi.yml
  format: yaml
  label: API7.ai Livez API
  slug: api7-livez-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-livez-api-openapi.yml
- filename: api7-messages-api-openapi.yml
  format: yaml
  label: API7.ai Messages API
  slug: api7-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-messages-api-openapi.yml
- filename: api7-metrics-api-openapi.yml
  format: yaml
  label: API7.ai Metrics API
  slug: api7-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-metrics-api-openapi.yml
- filename: api7-readyz-api-openapi.yml
  format: yaml
  label: API7.ai Readyz API
  slug: api7-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-readyz-api-openapi.yml
- filename: api7-status-api-openapi.yml
  format: yaml
  label: API7.ai Status API
  slug: api7-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-status-api-openapi.yml
- filename: api7-videos-api-openapi.yml
  format: yaml
  label: API7.ai Videos API
  slug: api7-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-videos-api-openapi.yml
- filename: api7-chat-completions-api-openapi.yml
  format: yaml
  label: API7.ai Chat Completions API
  slug: api7-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api7/openapi/api7-chat-completions-api-openapi.yml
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
  domain: api7.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: test1.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 08:32:33 2027 GMT
  host: api7.ai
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
- cert_expires: Feb 14 08:32:33 2027 GMT
  host: docs.api7.ai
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
- cert_expires: Feb 17 05:16:44 2027 GMT
  host: test1.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: API7.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API7.ai, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: API7.ai
provider_slug: api7
slug: api7-domain-security
source_filename: api7-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api7.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:32:33 2027 GMT\n  hsts: false\n- host: docs.api7.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:32:33 2027 GMT\n  hsts: false\n- host: test1.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 05:16:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: api7.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n\
  \  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: test1.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api7/security/api7-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- API Gateway
- AI Gateway
- Open Source
- Cloud
---
