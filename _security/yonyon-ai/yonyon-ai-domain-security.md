---
api_specs:
- filename: yonyon-ai-ask-api-openapi.yml
  format: yaml
  label: Yonyon AI Ask API
  slug: yonyon-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yonyon-ai/openapi/yonyon-ai-ask-api-openapi.yml
- filename: yonyon-ai-batch-api-openapi.yml
  format: yaml
  label: Yonyon AI Batch API
  slug: yonyon-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yonyon-ai/openapi/yonyon-ai-batch-api-openapi.yml
- filename: yonyon-ai-chat-api-openapi.yml
  format: yaml
  label: Yonyon AI Chat API
  slug: yonyon-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yonyon-ai/openapi/yonyon-ai-chat-api-openapi.yml
- filename: yonyon-ai-jobs-api-openapi.yml
  format: yaml
  label: Yonyon AI Jobs API
  slug: yonyon-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yonyon-ai/openapi/yonyon-ai-jobs-api-openapi.yml
- filename: yonyon-ai-projects-api-openapi.yml
  format: yaml
  label: Yonyon AI Projects API
  slug: yonyon-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yonyon-ai/openapi/yonyon-ai-projects-api-openapi.yml
- filename: yonyon-ai-yonyon-ai-public-api-api-openapi.yml
  format: yaml
  label: Yonyon AI Yonyon.ai Public API
  slug: yonyon-ai-yonyon-ai-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yonyon-ai/openapi/yonyon-ai-yonyon-ai-public-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yonyon.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 27 16:27:24 2027 GMT
  host: yonyon.ai
  hsts: true
  hsts_max_age: 15552000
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
name: Yonyon AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yonyon AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Yonyon AI
provider_slug: yonyon-ai
slug: yonyon-ai-domain-security
source_filename: yonyon-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yonyon.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:27:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: yonyon.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yonyon-ai/security/yonyon-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Agents
- Business Automation
- Software-as-a-Service
---
