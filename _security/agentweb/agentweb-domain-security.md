---
api_specs:
- filename: agentweb-agent-traffic-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Agent Traffic API
  slug: agentweb-agent-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-agent-traffic-api-openapi.yml
- filename: agentweb-billing-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Billing API
  slug: agentweb-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-billing-api-openapi.yml
- filename: agentweb-discovery-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Discovery API
  slug: agentweb-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-discovery-api-openapi.yml
- filename: agentweb-mcp-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. MCP API
  slug: agentweb-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-mcp-api-openapi.yml
- filename: agentweb-onboarding-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Onboarding API
  slug: agentweb-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-onboarding-api-openapi.yml
- filename: agentweb-policy-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Policy API
  slug: agentweb-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-policy-api-openapi.yml
- filename: agentweb-runtime-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Runtime API
  slug: agentweb-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-runtime-api-openapi.yml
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
  domain: agentweb.us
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
- cert_expires: Jan 15 12:22:22 2027 GMT
  host: www.agentweb.us
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 08:18:46 2027 GMT
  host: mcp.agentweb.us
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
- cert_expires: Mar  5 17:06:41 2027 GMT
  host: agentweb-telemetry.andreymarey20.workers.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agent Web Labs, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Web Labs, Inc., probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Agent Web Labs, Inc.
provider_slug: agentweb
slug: agentweb-domain-security
source_filename: agentweb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agentweb.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 12:22:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.agentweb.us\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 08:18:46 2027 GMT\n  hsts: null\n- host: agentweb-telemetry.andreymarey20.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 17:06:41 2027 GMT\n  hsts: false\ndomains:\n- domain: agentweb.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: workers.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentweb/security/agentweb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Browser Automation
- AI Agent Tools
- MCP API
- Signed‑in Site Actions
- Task Execution
- Developer Platform
---
