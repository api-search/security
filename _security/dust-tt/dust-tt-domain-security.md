---
api_specs:
- filename: dust-tt-agents-api-openapi.yml
  format: yaml
  label: Dust Agents API
  slug: dust-tt-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-agents-api-openapi.yml
- filename: dust-tt-apps-api-openapi.yml
  format: yaml
  label: Dust Apps API
  slug: dust-tt-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-apps-api-openapi.yml
- filename: dust-tt-conversations-api-openapi.yml
  format: yaml
  label: Dust Conversations API
  slug: dust-tt-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-conversations-api-openapi.yml
- filename: dust-tt-datasourceviews-api-openapi.yml
  format: yaml
  label: Dust DatasourceViews API
  slug: dust-tt-datasourceviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-datasourceviews-api-openapi.yml
- filename: dust-tt-feedbacks-api-openapi.yml
  format: yaml
  label: Dust Feedbacks API
  slug: dust-tt-feedbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-feedbacks-api-openapi.yml
- filename: dust-tt-mcp-api-openapi.yml
  format: yaml
  label: Dust MCP API
  slug: dust-tt-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-mcp-api-openapi.yml
- filename: dust-tt-mentions-api-openapi.yml
  format: yaml
  label: Dust Mentions API
  slug: dust-tt-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-mentions-api-openapi.yml
- filename: dust-tt-search-api-openapi.yml
  format: yaml
  label: Dust Search API
  slug: dust-tt-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-search-api-openapi.yml
- filename: dust-tt-skills-api-openapi.yml
  format: yaml
  label: Dust Skills API
  slug: dust-tt-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-skills-api-openapi.yml
- filename: dust-tt-spaces-api-openapi.yml
  format: yaml
  label: Dust Spaces API
  slug: dust-tt-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-spaces-api-openapi.yml
- filename: dust-tt-tools-api-openapi.yml
  format: yaml
  label: Dust Tools API
  slug: dust-tt-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-tools-api-openapi.yml
- filename: dust-tt-triggers-api-openapi.yml
  format: yaml
  label: Dust Triggers API
  slug: dust-tt-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-triggers-api-openapi.yml
- filename: dust-tt-analytics-api-openapi.yml
  format: yaml
  label: Dust Analytics API
  slug: dust-tt-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-analytics-api-openapi.yml
- filename: dust-tt-data-sources-api-openapi.yml
  format: yaml
  label: Dust Data Sources API
  slug: dust-tt-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dust-tt/openapi/dust-tt-data-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dust.tt
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - microsoft
  - notion
  - slack
  - zoom
hosts:
- cert_expires: Feb 11 16:59:29 2027 GMT
  host: www.dust.tt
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
- cert_expires: Feb 12 14:44:09 2027 GMT
  host: dust.tt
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
- cert_expires: Mar  7 07:11:28 2027 GMT
  host: docs.dust.tt
  hsts: true
  hsts_max_age: 63072000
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
name: Dust Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dust, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dust
provider_slug: dust-tt
slug: dust-tt-domain-security
source_filename: dust-tt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dust.tt\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:59:29 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: dust.tt\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:44:09 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: docs.dust.tt\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:11:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dust.tt\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - slack\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dust-tt/security/dust-tt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agents
- Artificial Intelligence
- Custom Workflows
- Data Sources
- Dust
- Enterprise AI
- Knowledge Management
- LLM
- MCP
- Multi-Model
- RAG
- AI Platform
- Multiplayer AI
- Software-as-a-Service
- LLM Applications
---
