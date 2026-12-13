---
api_specs:
- filename: sunsetmixing-com-agent-api-openapi.yml
  format: yaml
  label: Sunset Mixing Agent API
  slug: sunsetmixing-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunsetmixing-com/openapi/sunsetmixing-com-agent-api-openapi.yml
- filename: sunsetmixing-com-mcp-api-openapi.yml
  format: yaml
  label: Sunset Mixing MCP API
  slug: sunsetmixing-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunsetmixing-com/openapi/sunsetmixing-com-mcp-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-25'
    index:
    - alpn:
      - h2
      - http/1.1
      target: sunsetmixing.com
    published: true
  dnssec: true
  domain: sunsetmixing.com
  spf: true
hosts:
- cert_expires: Jan 29 16:18:09 2027 GMT
  host: sunsetmixing.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sunset Mixing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sunset Mixing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sunset Mixing
provider_slug: sunsetmixing-com
slug: sunsetmixing-com-domain-security
source_filename: sunsetmixing-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sunsetmixing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:18:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sunsetmixing.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: true\n    index:\n    - target: sunsetmixing.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/sunsetmixing-com/security/sunsetmixing-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Audio
- Mixing
- Mastering
- macOS
- Software-as-a-Service
- Company
---
