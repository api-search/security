---
api_specs:
- filename: publora-connections-api-openapi.yml
  format: yaml
  label: Publora Connections API
  slug: publora-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-connections-api-openapi.yml
- filename: publora-linkedin-analytics-api-openapi.yml
  format: yaml
  label: Publora LinkedIn Analytics API
  slug: publora-linkedin-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-linkedin-analytics-api-openapi.yml
- filename: publora-logs-api-openapi.yml
  format: yaml
  label: Publora Logs API
  slug: publora-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-logs-api-openapi.yml
- filename: publora-media-api-openapi.yml
  format: yaml
  label: Publora Media API
  slug: publora-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-media-api-openapi.yml
- filename: publora-platform-analytics-api-openapi.yml
  format: yaml
  label: Publora Platform Analytics API
  slug: publora-platform-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-platform-analytics-api-openapi.yml
- filename: publora-posts-api-openapi.yml
  format: yaml
  label: Publora Posts API
  slug: publora-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-posts-api-openapi.yml
- filename: publora-webhooks-api-openapi.yml
  format: yaml
  label: Publora Webhooks API
  slug: publora-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-webhooks-api-openapi.yml
- filename: publora-workspace-api-openapi.yml
  format: yaml
  label: Publora Workspace API
  slug: publora-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-workspace-api-openapi.yml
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
  domain: publora.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb  8 10:37:27 2027 GMT
  host: publora.com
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
- cert_expires: Feb 17 14:48:19 2027 GMT
  host: docs.publora.com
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
- cert_expires: Feb 17 14:48:19 2027 GMT
  host: api.publora.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Publora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Publora, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Publora
provider_slug: publora
slug: publora-domain-security
source_filename: publora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: publora.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:37:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.publora.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:48:19 2027 GMT\n  hsts: false\n- host: api.publora.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:48:19 2027 GMT\n  hsts: null\ndomains:\n- domain: publora.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/publora/security/publora-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Publishing
- Scheduling
- MCP
- Content
- Social Media Management
- Webhook
- AI Agents
---
