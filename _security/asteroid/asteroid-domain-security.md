---
api_specs:
- filename: asteroid-agent-profile-pools-api-openapi.yml
  format: yaml
  label: Asteroid Agent Profile Pools API
  slug: asteroid-agent-profile-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-agent-profile-pools-api-openapi.yml
- filename: asteroid-agent-profiles-api-openapi.yml
  format: yaml
  label: Asteroid Agent Profiles API
  slug: asteroid-agent-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-agent-profiles-api-openapi.yml
- filename: asteroid-agents-api-openapi.yml
  format: yaml
  label: Asteroid Agents API
  slug: asteroid-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-agents-api-openapi.yml
- filename: asteroid-context-api-openapi.yml
  format: yaml
  label: Asteroid Context API
  slug: asteroid-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-context-api-openapi.yml
- filename: asteroid-documentation-api-openapi.yml
  format: yaml
  label: Asteroid Documentation API
  slug: asteroid-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-documentation-api-openapi.yml
- filename: asteroid-execution-api-openapi.yml
  format: yaml
  label: Asteroid Execution API
  slug: asteroid-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-execution-api-openapi.yml
- filename: asteroid-files-api-openapi.yml
  format: yaml
  label: Asteroid Files API
  slug: asteroid-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-files-api-openapi.yml
- filename: asteroid-profile-groups-api-openapi.yml
  format: yaml
  label: Asteroid Profile Groups API
  slug: asteroid-profile-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-profile-groups-api-openapi.yml
- filename: asteroid-profiles-api-openapi.yml
  format: yaml
  label: Asteroid Profiles API
  slug: asteroid-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-profiles-api-openapi.yml
- filename: asteroid-schema-api-openapi.yml
  format: yaml
  label: Asteroid Schema API
  slug: asteroid-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-schema-api-openapi.yml
- filename: asteroid-secrets-api-openapi.yml
  format: yaml
  label: Asteroid Secrets API
  slug: asteroid-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-secrets-api-openapi.yml
- filename: asteroid-vault-api-openapi.yml
  format: yaml
  label: Asteroid Vault API
  slug: asteroid-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-vault-api-openapi.yml
- filename: asteroid-webhooks-api-openapi.yml
  format: yaml
  label: Asteroid Webhooks API
  slug: asteroid-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-webhooks-api-openapi.yml
- filename: asteroid-workflow-versions-api-openapi.yml
  format: yaml
  label: Asteroid Workflow Versions API
  slug: asteroid-workflow-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-workflow-versions-api-openapi.yml
- filename: asteroid-workflows-api-openapi.yml
  format: yaml
  label: Asteroid Workflows API
  slug: asteroid-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-workflows-api-openapi.yml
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
  domain: asteroid.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 23:23:33 2027 GMT
  host: asteroid.ai
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 17:30:44 2027 GMT
  host: docs.asteroid.ai
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 17:30:44 2027 GMT
  host: mcp.asteroid.ai
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Asteroid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Asteroid, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Asteroid
provider_slug: asteroid
slug: asteroid-domain-security
source_filename: asteroid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: asteroid.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:23:33 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: docs.asteroid.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:30:44 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: mcp.asteroid.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:30:44 2027 GMT\n  hsts: null\ndomains:\n- domain: asteroid.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/asteroid/security/asteroid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Browser Automation
- Computer Use
- AI Agents
- Healthcare
- Workflow Automation
- Prior Authorization
- MCP
---
