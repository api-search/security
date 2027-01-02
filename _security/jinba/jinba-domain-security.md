---
api_specs:
- filename: jinba-api-keys-api-openapi.yml
  format: yaml
  label: Jinba API Keys API
  slug: jinba-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-api-keys-api-openapi.yml
- filename: jinba-credits-api-openapi.yml
  format: yaml
  label: Jinba Credits API
  slug: jinba-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-credits-api-openapi.yml
- filename: jinba-execution-api-openapi.yml
  format: yaml
  label: Jinba Execution API
  slug: jinba-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-execution-api-openapi.yml
- filename: jinba-explore-api-openapi.yml
  format: yaml
  label: Jinba Explore API
  slug: jinba-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-explore-api-openapi.yml
- filename: jinba-flows-api-openapi.yml
  format: yaml
  label: Jinba Flows API
  slug: jinba-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-flows-api-openapi.yml
- filename: jinba-mcp-api-openapi.yml
  format: yaml
  label: Jinba MCP API
  slug: jinba-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-mcp-api-openapi.yml
- filename: jinba-members-api-openapi.yml
  format: yaml
  label: Jinba Members API
  slug: jinba-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-members-api-openapi.yml
- filename: jinba-organizations-api-openapi.yml
  format: yaml
  label: Jinba Organizations API
  slug: jinba-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-organizations-api-openapi.yml
- filename: jinba-public-api-openapi.yml
  format: yaml
  label: Jinba Public API
  slug: jinba-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-public-api-openapi.yml
- filename: jinba-runs-api-openapi.yml
  format: yaml
  label: Jinba Runs API
  slug: jinba-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-runs-api-openapi.yml
- filename: jinba-tools-api-openapi.yml
  format: yaml
  label: Jinba Tools API
  slug: jinba-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-tools-api-openapi.yml
- filename: jinba-versions-api-openapi.yml
  format: yaml
  label: Jinba Versions API
  slug: jinba-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-versions-api-openapi.yml
- filename: jinba-webhooks-api-openapi.yml
  format: yaml
  label: Jinba Webhooks API
  slug: jinba-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-webhooks-api-openapi.yml
- filename: jinba-tool-sets-api-openapi.yml
  format: yaml
  label: Jinba Tool Sets API
  slug: jinba-tool-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jinba/openapi/jinba-tool-sets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: jinba.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jinba.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 13 05:59:13 2027 GMT
  host: jinba.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 02:29:23 2027 GMT
  host: docs.jinba.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: toolbox-api.jinba.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jinba Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jinba, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Jinba
provider_slug: jinba
slug: jinba-domain-security
source_filename: jinba-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jinba.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 05:59:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.jinba.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:29:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: toolbox-api.jinba.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: jinba.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: jinba.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jinba/security/jinba-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Artificial Intelligence
- Agents
- Workflow Automation
- Enterprise
- MCP
- Low-Code
- Developer Tools
- Tools
- Automation
---
