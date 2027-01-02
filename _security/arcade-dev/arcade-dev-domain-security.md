---
api_specs:
- filename: arcade-dev-authorization-api-openapi.yml
  format: yaml
  label: arcade-dev Authorization API
  slug: arcade-dev-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-authorization-api-openapi.yml
- filename: arcade-dev-gateways-api-openapi.yml
  format: yaml
  label: arcade-dev Gateways API
  slug: arcade-dev-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-gateways-api-openapi.yml
- filename: arcade-dev-hooks-api-openapi.yml
  format: yaml
  label: arcade-dev Hooks API
  slug: arcade-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-hooks-api-openapi.yml
- filename: arcade-dev-llm-api-openapi.yml
  format: yaml
  label: arcade-dev LLM API
  slug: arcade-dev-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-llm-api-openapi.yml
- filename: arcade-dev-operations-api-openapi.yml
  format: yaml
  label: arcade-dev Operations API
  slug: arcade-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-operations-api-openapi.yml
- filename: arcade-dev-plugins-api-openapi.yml
  format: yaml
  label: arcade-dev Plugins API
  slug: arcade-dev-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-plugins-api-openapi.yml
- filename: arcade-dev-admin-api-openapi.yml
  format: yaml
  label: Arcade.dev Admin API
  slug: arcade-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-admin-api-openapi.yml
- filename: arcade-dev-tools-api-openapi.yml
  format: yaml
  label: Arcade.dev Tools API
  slug: arcade-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-tools-api-openapi.yml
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
  dnssec_validated: false
  domain: arcade.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jan 28 22:03:47 2027 GMT
  host: www.arcade.dev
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
- cert_expires: Feb 14 21:15:11 2027 GMT
  host: arcade.dev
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
- cert_expires: Jan 25 02:02:29 2027 GMT
  host: docs.arcade.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arcade.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arcade.dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Arcade.dev
provider_slug: arcade-dev
slug: arcade-dev-domain-security
source_filename: arcade-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.arcade.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:03:47 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: arcade.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:15:11 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.arcade.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:02:29 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: arcade.dev\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arcade-dev/security/arcade-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Authorization
- LLM
- Plugins
- Agents
- MCP
- AI Agents
- Authentication
- Tool Calling
- Agent Infrastructure
- Integration
---
