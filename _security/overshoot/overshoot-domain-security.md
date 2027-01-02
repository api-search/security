---
api_specs:
- filename: overshoot-billing-api-openapi.yml
  format: yaml
  label: Overshoot Billing API
  slug: overshoot-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overshoot/openapi/overshoot-billing-api-openapi.yml
- filename: overshoot-healthz-api-openapi.yml
  format: yaml
  label: Overshoot Healthz API
  slug: overshoot-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overshoot/openapi/overshoot-healthz-api-openapi.yml
- filename: overshoot-metrics-api-openapi.yml
  format: yaml
  label: Overshoot Metrics API
  slug: overshoot-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overshoot/openapi/overshoot-metrics-api-openapi.yml
- filename: overshoot-models-api-openapi.yml
  format: yaml
  label: Overshoot Models API
  slug: overshoot-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overshoot/openapi/overshoot-models-api-openapi.yml
- filename: overshoot-readyz-api-openapi.yml
  format: yaml
  label: Overshoot Readyz API
  slug: overshoot-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overshoot/openapi/overshoot-readyz-api-openapi.yml
- filename: overshoot-streams-api-openapi.yml
  format: yaml
  label: Overshoot Streams API
  slug: overshoot-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overshoot/openapi/overshoot-streams-api-openapi.yml
- filename: overshoot-v1beta-api-openapi.yml
  format: yaml
  label: Overshoot V1beta API
  slug: overshoot-v1beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overshoot/openapi/overshoot-v1beta-api-openapi.yml
- filename: overshoot-chat-completions-api-openapi.yml
  format: yaml
  label: Overshoot Chat Completions API
  slug: overshoot-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overshoot/openapi/overshoot-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: overshoot.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 10:25:35 2027 GMT
  host: www.overshoot.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 19:45:10 2027 GMT
  host: docs.overshoot.ai
  hsts: true
  hsts_max_age: 63072000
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
- host: api.overshoot.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Overshoot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Overshoot, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Overshoot
provider_slug: overshoot
slug: overshoot-domain-security
source_filename: overshoot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.overshoot.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:25:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.overshoot.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:45:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.overshoot.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: overshoot.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/overshoot/security/overshoot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Computer Vision
- Video
- Video Understanding
- Vision Language Models
- Real-Time
- Streaming
- WebRTC
- Inference
- Multi-Modal
- Machine Learning
---
