---
api_specs:
- filename: observeai-ack-dispute-flow-api-openapi.yml
  format: yaml
  label: Observe.AI Ack Dispute Flow API
  slug: observeai-ack-dispute-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/observeai/openapi/observeai-ack-dispute-flow-api-openapi.yml
- filename: observeai-authentication-api-openapi.yml
  format: yaml
  label: Observe.AI Authentication API
  slug: observeai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/observeai/openapi/observeai-authentication-api-openapi.yml
- filename: observeai-coachings-api-openapi.yml
  format: yaml
  label: Observe.AI Coachings API
  slug: observeai-coachings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/observeai/openapi/observeai-coachings-api-openapi.yml
- filename: observeai-dsr-api-openapi.yml
  format: yaml
  label: Observe.AI DSR API
  slug: observeai-dsr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/observeai/openapi/observeai-dsr-api-openapi.yml
- filename: observeai-evaluations-api-openapi.yml
  format: yaml
  label: Observe.AI Evaluations API
  slug: observeai-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/observeai/openapi/observeai-evaluations-api-openapi.yml
- filename: observeai-interactions-api-openapi.yml
  format: yaml
  label: Observe.AI Interactions API
  slug: observeai-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/observeai/openapi/observeai-interactions-api-openapi.yml
- filename: observeai-summary-api-openapi.yml
  format: yaml
  label: Observe.AI Summary API
  slug: observeai-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/observeai/openapi/observeai-summary-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: observe.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 25 14:01:55 2027 GMT
  host: www.observe.ai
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
- cert_expires: Jun  3 00:31:51 2027 GMT
  host: api-docs.observe.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 00:31:51 2027 GMT
  host: kong.observe.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Observe.AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Observe.AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Observe.AI
provider_slug: observeai
slug: observeai-domain-security
source_filename: observeai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.observe.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.observe.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 00:31:51 2027 GMT\n  hsts: false\n- host: kong.observe.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 00:31:51 2027 GMT\n  hsts: null\ndomains:\n- domain: observe.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n\
  \  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/observeai/security/observeai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ai Apps
- Contact Center
- Conversation Intelligence
- Customer Service
- AI Agents
- Voice AI
- Quality Assurance
- Reporting
- OpenAPI
- Speech Analytics
- Conversational AI
---
