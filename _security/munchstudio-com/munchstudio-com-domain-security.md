---
api_specs:
- filename: munchstudio-com-a2a-api-openapi.yml
  format: yaml
  label: Munch Studio A2A API
  slug: munchstudio-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-a2a-api-openapi.yml
- filename: munchstudio-com-agent-files-api-openapi.yml
  format: yaml
  label: Munch Studio Agent files API
  slug: munchstudio-com-agent-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-agent-files-api-openapi.yml
- filename: munchstudio-com-mcp-api-openapi.yml
  format: yaml
  label: Munch Studio MCP API
  slug: munchstudio-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-mcp-api-openapi.yml
- filename: munchstudio-com-search-api-openapi.yml
  format: yaml
  label: Munch Studio Search API
  slug: munchstudio-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: munchstudio.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Jan 25 04:44:07 2027 GMT
  host: munchstudio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Munch Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Munch Studio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Munch Studio
provider_slug: munchstudio-com
slug: munchstudio-com-domain-security
source_filename: munchstudio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: munchstudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 04:44:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: munchstudio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/munchstudio-com/security/munchstudio-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agency Tools
- Content Creation
- Social Media
- Social Media Management
- Artificial Intelligence
- Marketing
- Video
- MCP
- A2A
---
