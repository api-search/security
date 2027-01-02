---
api_specs:
- filename: replylayer-ai-account-api-openapi.yml
  format: yaml
  label: ReplyLayer Account API
  slug: replylayer-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-account-api-openapi.yml
- filename: replylayer-ai-attachments-api-openapi.yml
  format: yaml
  label: ReplyLayer Attachments API
  slug: replylayer-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-attachments-api-openapi.yml
- filename: replylayer-ai-domains-api-openapi.yml
  format: yaml
  label: ReplyLayer Domains API
  slug: replylayer-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-domains-api-openapi.yml
- filename: replylayer-ai-drafts-api-openapi.yml
  format: yaml
  label: ReplyLayer Drafts API
  slug: replylayer-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-drafts-api-openapi.yml
- filename: replylayer-ai-inbound-firewall-api-openapi.yml
  format: yaml
  label: ReplyLayer Inbound Firewall API
  slug: replylayer-ai-inbound-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-inbound-firewall-api-openapi.yml
- filename: replylayer-ai-legal-holds-api-openapi.yml
  format: yaml
  label: ReplyLayer Legal Holds API
  slug: replylayer-ai-legal-holds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-legal-holds-api-openapi.yml
- filename: replylayer-ai-mailboxes-api-openapi.yml
  format: yaml
  label: ReplyLayer Mailboxes API
  slug: replylayer-ai-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-mailboxes-api-openapi.yml
- filename: replylayer-ai-messages-api-openapi.yml
  format: yaml
  label: ReplyLayer Messages API
  slug: replylayer-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-messages-api-openapi.yml
- filename: replylayer-ai-policy-api-openapi.yml
  format: yaml
  label: ReplyLayer Policy API
  slug: replylayer-ai-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-policy-api-openapi.yml
- filename: replylayer-ai-recipient-allowlist-api-openapi.yml
  format: yaml
  label: ReplyLayer Recipient Allowlist API
  slug: replylayer-ai-recipient-allowlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-recipient-allowlist-api-openapi.yml
- filename: replylayer-ai-recipients-api-openapi.yml
  format: yaml
  label: ReplyLayer Recipients API
  slug: replylayer-ai-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-recipients-api-openapi.yml
- filename: replylayer-ai-simulator-api-openapi.yml
  format: yaml
  label: ReplyLayer Simulator API
  slug: replylayer-ai-simulator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-simulator-api-openapi.yml
- filename: replylayer-ai-suppressions-api-openapi.yml
  format: yaml
  label: ReplyLayer Suppressions API
  slug: replylayer-ai-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-suppressions-api-openapi.yml
- filename: replylayer-ai-threads-api-openapi.yml
  format: yaml
  label: ReplyLayer Threads API
  slug: replylayer-ai-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-threads-api-openapi.yml
- filename: replylayer-ai-webhooks-api-openapi.yml
  format: yaml
  label: ReplyLayer Webhooks API
  slug: replylayer-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-webhooks-api-openapi.yml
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
  domain: replylayer.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 06:04:32 2027 GMT
  host: replylayer.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  4 12:10:08 2027 GMT
  host: api.replylayer.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ReplyLayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReplyLayer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ReplyLayer
provider_slug: replylayer-ai
slug: replylayer-ai-domain-security
source_filename: replylayer-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: replylayer.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:04:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.replylayer.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:10:08 2027 GMT\n  hsts: null\ndomains:\n- domain: replylayer.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/replylayer-ai/security/replylayer-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Email
- Security
- Automation
- Software-as-a-Service
- Communications
---
