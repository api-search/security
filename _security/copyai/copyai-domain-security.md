---
api_specs:
- filename: copyai-copy-ai-api-api-openapi.yml
  format: yaml
  label: Copy.ai Copy.ai API
  slug: copyai-copy-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyai/openapi/copyai-copy-ai-api-api-openapi.yml
- filename: copyai-webhook-api-openapi.yml
  format: yaml
  label: Copy.ai Webhook API
  slug: copyai-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyai/openapi/copyai-webhook-api-openapi.yml
- filename: copyai-workflow-api-openapi.yml
  format: yaml
  label: Copy.ai Workflow API
  slug: copyai-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copyai/openapi/copyai-workflow-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: copy.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 07:40:19 2027 GMT
  host: www.copy.ai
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
- cert_expires: Mar  1 04:01:36 2027 GMT
  host: api.copy.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Copy.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Copy.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Copy.ai
provider_slug: copyai
slug: copyai-domain-security
source_filename: copyai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.copy.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:40:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.copy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 04:01:36 2027 GMT\n  hsts: null\ndomains:\n- domain: copy.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/copyai/security/copyai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Marketing
- Content Generation
- Automation
- Software-as-a-Service
- Company
---
