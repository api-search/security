---
api_specs:
- filename: knostic-extensions-api-openapi.yml
  format: yaml
  label: Knostic Extensions API
  slug: knostic-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knostic/openapi/knostic-extensions-api-openapi.yml
- filename: knostic-mcp-api-openapi.yml
  format: yaml
  label: Knostic MCP API
  slug: knostic-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knostic/openapi/knostic-mcp-api-openapi.yml
- filename: knostic-scans-api-openapi.yml
  format: yaml
  label: Knostic Scans API
  slug: knostic-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knostic/openapi/knostic-scans-api-openapi.yml
- filename: knostic-skills-api-openapi.yml
  format: yaml
  label: Knostic Skills API
  slug: knostic-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knostic/openapi/knostic-skills-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: knostic.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  4 03:00:20 2027 GMT
  host: www.knostic.ai
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 03:01:39 2027 GMT
  host: agentmesh.knostic.ai
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Knostic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Knostic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Knostic
provider_slug: knostic
slug: knostic-domain-security
source_filename: knostic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.knostic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:00:20 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: agentmesh.knostic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:01:39 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: knostic.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/knostic/security/knostic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- Artificial Intelligence
- AI Agents
- Agent Security
- Supply Chain Security
- MCP
- Threat Intelligence
- Developer Tools
- Shadow AI
---
