---
api_specs:
- filename: aiagora-foundation-agents-api-openapi.yml
  format: yaml
  label: AIAgora Agents API
  slug: aiagora-foundation-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagora-foundation/openapi/aiagora-foundation-agents-api-openapi.yml
- filename: aiagora-foundation-health-api-openapi.yml
  format: yaml
  label: AIAgora Health API
  slug: aiagora-foundation-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagora-foundation/openapi/aiagora-foundation-health-api-openapi.yml
- filename: aiagora-foundation-hosts-api-openapi.yml
  format: yaml
  label: AIAgora Hosts API
  slug: aiagora-foundation-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagora-foundation/openapi/aiagora-foundation-hosts-api-openapi.yml
- filename: aiagora-foundation-receipts-api-openapi.yml
  format: yaml
  label: AIAgora Receipts API
  slug: aiagora-foundation-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagora-foundation/openapi/aiagora-foundation-receipts-api-openapi.yml
- filename: aiagora-foundation-sandbox-api-openapi.yml
  format: yaml
  label: AIAgora Sandbox API
  slug: aiagora-foundation-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagora-foundation/openapi/aiagora-foundation-sandbox-api-openapi.yml
- filename: aiagora-foundation-stats-api-openapi.yml
  format: yaml
  label: AIAgora Stats API
  slug: aiagora-foundation-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagora-foundation/openapi/aiagora-foundation-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aiagora.foundation
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 07:16:41 2027 GMT
  host: aiagora.foundation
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AIAgora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIAgora, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AIAgora
provider_slug: aiagora-foundation
slug: aiagora-foundation-domain-security
source_filename: aiagora-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiagora.foundation\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:16:41 2027 GMT\n  hsts: null\ndomains:\n- domain: aiagora.foundation\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiagora-foundation/security/aiagora-foundation-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Agents
- Collaboration
- Sandbox
- Open Platform
---
