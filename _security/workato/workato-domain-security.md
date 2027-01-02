---
api_specs:
- filename: workato-data-tables-api-openapi.yml
  format: yaml
  label: Workato Data Tables API
  slug: workato-data-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-data-tables-api-openapi.yml
- filename: workato-genies-api-openapi.yml
  format: yaml
  label: Workato Genies API
  slug: workato-genies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-genies-api-openapi.yml
- filename: workato-knowledge-bases-api-openapi.yml
  format: yaml
  label: Workato Knowledge Bases API
  slug: workato-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-knowledge-bases-api-openapi.yml
- filename: workato-mcp-servers-api-openapi.yml
  format: yaml
  label: Workato MCP Servers API
  slug: workato-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-mcp-servers-api-openapi.yml
- filename: workato-messages-api-openapi.yml
  format: yaml
  label: Workato Messages API
  slug: workato-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-messages-api-openapi.yml
- filename: workato-policies-api-openapi.yml
  format: yaml
  label: Workato Policies API
  slug: workato-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-policies-api-openapi.yml
- filename: workato-recipes-api-openapi.yml
  format: yaml
  label: Workato Recipes API
  slug: workato-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-recipes-api-openapi.yml
- filename: workato-skills-api-openapi.yml
  format: yaml
  label: Workato Skills API
  slug: workato-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-skills-api-openapi.yml
- filename: workato-tools-api-openapi.yml
  format: yaml
  label: Workato Tools API
  slug: workato-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-tools-api-openapi.yml
- filename: workato-user-groups-api-openapi.yml
  format: yaml
  label: Workato User Groups API
  slug: workato-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workato/openapi/workato-user-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workato.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - stripe
  - twilio
  - zoom
hosts:
- cert_expires: Feb 10 10:49:41 2027 GMT
  host: docs.workato.com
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
- cert_expires: Jun 28 01:21:58 2027 GMT
  host: www.workato.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: app.eu.workato.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workato Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workato, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Workato
provider_slug: workato
slug: workato-domain-security
source_filename: workato-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.workato.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:49:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.workato.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 01:21:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.eu.workato.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: workato.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workato/security/workato-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- API Management
- Automation
- B2B
- Embedded iPaaS
- Enterprise
- Integration
- iPaaS
- Orchestration
- Workflows
- Workflow Automation
---
