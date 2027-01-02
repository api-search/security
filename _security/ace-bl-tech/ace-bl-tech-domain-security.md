---
api_specs:
- filename: ace-bl-tech-agent-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Agent API
  slug: ace-bl-tech-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-agent-api-openapi.yml
- filename: ace-bl-tech-apps-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Apps API
  slug: ace-bl-tech-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-apps-api-openapi.yml
- filename: ace-bl-tech-catalog-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Catalog API
  slug: ace-bl-tech-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-catalog-api-openapi.yml
- filename: ace-bl-tech-connections-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Connections API
  slug: ace-bl-tech-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-connections-api-openapi.yml
- filename: ace-bl-tech-custom-connectors-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Custom Connectors API
  slug: ace-bl-tech-custom-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-custom-connectors-api-openapi.yml
- filename: ace-bl-tech-events-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Events API
  slug: ace-bl-tech-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-events-api-openapi.yml
- filename: ace-bl-tech-mcp-api-openapi.yml
  format: yaml
  label: Ace AI Assistant MCP API
  slug: ace-bl-tech-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-mcp-api-openapi.yml
- filename: ace-bl-tech-me-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Me API
  slug: ace-bl-tech-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-me-api-openapi.yml
- filename: ace-bl-tech-runs-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Runs API
  slug: ace-bl-tech-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-runs-api-openapi.yml
- filename: ace-bl-tech-tools-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Tools API
  slug: ace-bl-tech-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-tools-api-openapi.yml
- filename: ace-bl-tech-triggers-api-openapi.yml
  format: yaml
  label: Ace AI Assistant Triggers API
  slug: ace-bl-tech-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ace-bl-tech/openapi/ace-bl-tech-triggers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: ace-bl.tech
    published: true
  dnssec: true
  dnssec_validated: true
  domain: ace-bl.tech
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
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
  domain: tryacee.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 07:45:06 2027 GMT
  host: ace-bl.tech
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 10 20:01:57 2027 GMT
  host: tryacee.com
  hsts: true
  hsts_max_age: 31536000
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
name: Ace AI Assistant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ace AI Assistant, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ace AI Assistant
provider_slug: ace-bl-tech
slug: ace-bl-tech-domain-security
source_filename: ace-bl-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ace-bl.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 07:45:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: tryacee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:01:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ace-bl.tech\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: ace-bl.tech\n\
  \      alpn:\n      - h2\n      - http/1.1\n    agents: []\n- domain: tryacee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ace-bl-tech/security/ace-bl-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Productivity
- Assistant
- macOS
- Windows
- iOS
---
