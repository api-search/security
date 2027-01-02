---
api_specs:
- filename: paradigma-admin-api-openapi.yml
  format: yaml
  label: Paradigma Admin API
  slug: paradigma-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-admin-api-openapi.yml
- filename: paradigma-auth-api-openapi.yml
  format: yaml
  label: Paradigma Auth API
  slug: paradigma-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-auth-api-openapi.yml
- filename: paradigma-author-links-api-openapi.yml
  format: yaml
  label: Paradigma Author Links API
  slug: paradigma-author-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-author-links-api-openapi.yml
- filename: paradigma-blobs-api-openapi.yml
  format: yaml
  label: Paradigma Blobs API
  slug: paradigma-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-blobs-api-openapi.yml
- filename: paradigma-credits-api-openapi.yml
  format: yaml
  label: Paradigma Credits API
  slug: paradigma-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-credits-api-openapi.yml
- filename: paradigma-feedback-api-openapi.yml
  format: yaml
  label: Paradigma Feedback API
  slug: paradigma-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-feedback-api-openapi.yml
- filename: paradigma-graphs-api-openapi.yml
  format: yaml
  label: Paradigma Graphs API
  slug: paradigma-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-graphs-api-openapi.yml
- filename: paradigma-mcp-api-keys-api-openapi.yml
  format: yaml
  label: Paradigma MCP API Keys API
  slug: paradigma-mcp-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-mcp-api-keys-api-openapi.yml
- filename: paradigma-mcp-api-openapi.yml
  format: yaml
  label: Paradigma MCP API
  slug: paradigma-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-mcp-api-openapi.yml
- filename: paradigma-nodes-api-openapi.yml
  format: yaml
  label: Paradigma Nodes API
  slug: paradigma-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-nodes-api-openapi.yml
- filename: paradigma-repositories-api-openapi.yml
  format: yaml
  label: Paradigma Repositories API
  slug: paradigma-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-repositories-api-openapi.yml
- filename: paradigma-resources-api-openapi.yml
  format: yaml
  label: Paradigma Resources API
  slug: paradigma-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-resources-api-openapi.yml
- filename: paradigma-updates-api-openapi.yml
  format: yaml
  label: Paradigma Updates API
  slug: paradigma-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-updates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paradigma.inc
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 26 05:36:25 2027 GMT
  host: paradigma.inc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Paradigma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paradigma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Paradigma
provider_slug: paradigma
slug: paradigma-domain-security
source_filename: paradigma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paradigma.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:36:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: paradigma.inc\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paradigma/security/paradigma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Research
- Scientific Discovery
- Knowledge Graph
- MCP
- Agents
- Compute
---
