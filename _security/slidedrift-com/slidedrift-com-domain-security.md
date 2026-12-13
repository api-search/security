---
api_specs:
- filename: slidedrift-com-discovery-api-openapi.yml
  format: yaml
  label: SlideDrift Discovery API
  slug: slidedrift-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-discovery-api-openapi.yml
- filename: slidedrift-com-mcp-api-openapi.yml
  format: yaml
  label: SlideDrift MCP API
  slug: slidedrift-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-mcp-api-openapi.yml
- filename: slidedrift-com-openapi-json-api-openapi.yml
  format: yaml
  label: SlideDrift Openapi.json API
  slug: slidedrift-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-openapi-json-api-openapi.yml
- filename: slidedrift-com-slidedrift-agent-api-api-openapi.yml
  format: yaml
  label: SlideDrift SlideDrift Agent API
  slug: slidedrift-com-slidedrift-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-slidedrift-agent-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: slidedrift.com
  spf: true
hosts:
- cert_expires: Jan 17 15:38:00 2027 GMT
  host: slidedrift.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SlideDrift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SlideDrift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SlideDrift
provider_slug: slidedrift-com
slug: slidedrift-com-domain-security
source_filename: slidedrift-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slidedrift.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:38:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: slidedrift.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slidedrift-com/security/slidedrift-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Software-as-a-Service
- LinkedIn
- Content Creation
- Automation
---
