---
api_specs:
- filename: anew-a2a-api-openapi.yml
  format: yaml
  label: anew A2a API
  slug: anew-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anew/openapi/anew-a2a-api-openapi.yml
- filename: anew-mcp-api-openapi.yml
  format: yaml
  label: anew MCP API
  slug: anew-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anew/openapi/anew-mcp-api-openapi.yml
- filename: anew-pages-api-openapi.yml
  format: yaml
  label: anew Pages API
  slug: anew-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anew/openapi/anew-pages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: anew.page
    published: true
  dnssec: true
  dnssec_validated: true
  domain: anew.page
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 16:59:48 2027 GMT
  host: www.anew.page
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 27 10:20:05 2027 GMT
  host: anew.page
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: anew Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for anew, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: anew
provider_slug: anew
slug: anew-domain-security
source_filename: anew-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.anew.page\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:59:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: anew.page\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 10:20:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: anew.page\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: anew.page\n      alpn:\n      - h2\n      - h3\n  \
  \  agents: []\n"
source_yaml_url: https://artifacts.apis.io/anew/security/anew-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- HTML
- Webpage
- Websites
- URLs
- Encode
- Share
- Web Publishing
- Developer Tools
- MCP
- A2A
- AI / Agent Tooling
- llms.txt
- Agents.txt
- Agent Skills
- WebMCP
- OpenAPI
- stateless
- Immutable
- No Auth
- Static Sites
- Url Encoding
---
