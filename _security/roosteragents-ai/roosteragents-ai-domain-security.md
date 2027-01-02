---
api_specs:
- filename: roosteragents-ai-agent-readiness-api-openapi.yml
  format: yaml
  label: roosteragents-ai Agent Readiness API
  slug: roosteragents-ai-agent-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roosteragents-ai/openapi/roosteragents-ai-agent-readiness-api-openapi.yml
- filename: roosteragents-ai-gateway-api-openapi.yml
  format: yaml
  label: roosteragents-ai Gateway API
  slug: roosteragents-ai-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roosteragents-ai/openapi/roosteragents-ai-gateway-api-openapi.yml
- filename: roosteragents-ai-mcp-api-openapi.yml
  format: yaml
  label: roosteragents-ai MCP API
  slug: roosteragents-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roosteragents-ai/openapi/roosteragents-ai-mcp-api-openapi.yml
- filename: roosteragents-ai-scan-api-openapi.yml
  format: yaml
  label: roosteragents-ai Scan API
  slug: roosteragents-ai-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roosteragents-ai/openapi/roosteragents-ai-scan-api-openapi.yml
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
  dnssec_validated: false
  domain: roosteragents.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workers.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 21:00:34 2027 GMT
  host: roosteragents.ai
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
- cert_expires: Mar  6 00:58:35 2027 GMT
  host: rooster-meter.roosteragents.workers.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: roosteragents-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for roosteragents-ai, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: roosteragents-ai
provider_slug: roosteragents-ai
slug: roosteragents-ai-domain-security
source_filename: roosteragents-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roosteragents.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:00:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: rooster-meter.roosteragents.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:58:35 2027 GMT\n  hsts: false\ndomains:\n- domain: roosteragents.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: workers.dev\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roosteragents-ai/security/roosteragents-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Marketing
- Automation
- Software-as-a-Service
- Data
---
