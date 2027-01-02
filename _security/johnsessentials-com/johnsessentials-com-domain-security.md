---
api_specs:
- filename: johnsessentials-com-agent-api-openapi.yml
  format: yaml
  label: John\'s Essentials Agent API
  slug: johnsessentials-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-agent-api-openapi.yml
- filename: johnsessentials-com-authentication-api-openapi.yml
  format: yaml
  label: John\'s Essentials Authentication API
  slug: johnsessentials-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-authentication-api-openapi.yml
- filename: johnsessentials-com-files-api-openapi.yml
  format: yaml
  label: John\'s Essentials Files API
  slug: johnsessentials-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-files-api-openapi.yml
- filename: johnsessentials-com-mcp-api-openapi.yml
  format: yaml
  label: John\'s Essentials MCP API
  slug: johnsessentials-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-mcp-api-openapi.yml
- filename: johnsessentials-com-memory-api-openapi.yml
  format: yaml
  label: John\'s Essentials Memory API
  slug: johnsessentials-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-memory-api-openapi.yml
- filename: johnsessentials-com-openai-compatibility-api-openapi.yml
  format: yaml
  label: John\'s Essentials OpenAI Compatibility API
  slug: johnsessentials-com-openai-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-openai-compatibility-api-openapi.yml
- filename: johnsessentials-com-organizations-api-openapi.yml
  format: yaml
  label: John\'s Essentials Organizations API
  slug: johnsessentials-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-organizations-api-openapi.yml
- filename: johnsessentials-com-status-api-openapi.yml
  format: yaml
  label: John\'s Essentials Status API
  slug: johnsessentials-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-status-api-openapi.yml
- filename: johnsessentials-com-tools-api-openapi.yml
  format: yaml
  label: John\'s Essentials Tools API
  slug: johnsessentials-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-tools-api-openapi.yml
- filename: johnsessentials-com-webhooks-api-openapi.yml
  format: yaml
  label: John\'s Essentials Webhooks API
  slug: johnsessentials-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-webhooks-api-openapi.yml
- filename: johnsessentials-com-workflows-api-openapi.yml
  format: yaml
  label: John\'s Essentials Workflows API
  slug: johnsessentials-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-workflows-api-openapi.yml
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
  domain: johnsessentials.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 10:29:14 2027 GMT
  host: johnsessentials.com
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
- cert_expires: Mar  1 10:29:14 2027 GMT
  host: api.johnsessentials.com
  hsts: true
  hsts_max_age: 63072000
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
name: John\'s Essentials Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for John\''s Essentials, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: John\'s Essentials
provider_slug: johnsessentials-com
slug: johnsessentials-com-domain-security
source_filename: johnsessentials-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: johnsessentials.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:29:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.johnsessentials.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 10:29:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: johnsessentials.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/johnsessentials-com/security/johnsessentials-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- File Processing
- AI Tools
- Automation
- Document Management
- Media Conversion
---
