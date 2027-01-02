---
api_specs:
- filename: nooks-accounts-api-openapi.yml
  format: yaml
  label: Nooks Accounts API
  slug: nooks-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-accounts-api-openapi.yml
- filename: nooks-calls-api-openapi.yml
  format: yaml
  label: Nooks Calls API
  slug: nooks-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-calls-api-openapi.yml
- filename: nooks-emails-api-openapi.yml
  format: yaml
  label: Nooks Emails API
  slug: nooks-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-emails-api-openapi.yml
- filename: nooks-introspection-api-openapi.yml
  format: yaml
  label: Nooks Introspection API
  slug: nooks-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-introspection-api-openapi.yml
- filename: nooks-mailboxes-api-openapi.yml
  format: yaml
  label: Nooks Mailboxes API
  slug: nooks-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-mailboxes-api-openapi.yml
- filename: nooks-nooks-sequencing-api-api-openapi.yml
  format: yaml
  label: Nooks Sequencing API
  slug: nooks-nooks-sequencing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-nooks-sequencing-api-api-openapi.yml
- filename: nooks-notes-api-openapi.yml
  format: yaml
  label: Nooks Notes API
  slug: nooks-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-notes-api-openapi.yml
- filename: nooks-prospects-api-openapi.yml
  format: yaml
  label: Nooks Prospects API
  slug: nooks-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-prospects-api-openapi.yml
- filename: nooks-sequences-api-openapi.yml
  format: yaml
  label: Nooks Sequences API
  slug: nooks-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-sequences-api-openapi.yml
- filename: nooks-sequencesteps-api-openapi.yml
  format: yaml
  label: Nooks Sequence Steps API
  slug: nooks-sequencesteps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-sequencesteps-api-openapi.yml
- filename: nooks-tasks-api-openapi.yml
  format: yaml
  label: Nooks Tasks API
  slug: nooks-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-tasks-api-openapi.yml
- filename: nooks-users-api-openapi.yml
  format: yaml
  label: Nooks Users API
  slug: nooks-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-users-api-openapi.yml
- filename: nooks-call-dispositions-api-openapi.yml
  format: yaml
  label: Nooks Call Dispositions API
  slug: nooks-call-dispositions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-call-dispositions-api-openapi.yml
- filename: nooks-email-templates-api-openapi.yml
  format: yaml
  label: Nooks Email Templates API
  slug: nooks-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-email-templates-api-openapi.yml
- filename: nooks-sequence-states-api-openapi.yml
  format: yaml
  label: Nooks Sequence States API
  slug: nooks-sequence-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nooks/openapi/nooks-sequence-states-api-openapi.yml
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
  domain: nooks.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - slack
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nooks.in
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
  - cisco
  - google
  - microsoft
  - notion
  - openai
  - slack
  - zoom
hosts:
- cert_expires: Mar  5 02:18:56 2027 GMT
  host: www.nooks.ai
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
- cert_expires: Feb 28 22:31:50 2027 GMT
  host: developer.nooks.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 17:15:11 2027 GMT
  host: mcp.nooks.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nooks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nooks, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nooks
provider_slug: nooks
slug: nooks-domain-security
source_filename: nooks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nooks.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 02:18:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.nooks.in\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 22:31:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.nooks.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 17:15:11 2027 GMT\n  hsts: null\ndomains:\n- domain: nooks.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n\
  \  - microsoft\n  - notion\n  - openai\n  - slack\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nooks.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nooks/security/nooks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Sales Engagement
- Sales Dialer
- AI SDR
- Outbound Sales
- Sales Coaching
- Revenue Operations
- Sales Sequencing
- CRM Integration
- Agents
- MCP
---
