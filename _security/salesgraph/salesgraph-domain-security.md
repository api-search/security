---
api_specs:
- filename: salesgraph-audit-api-openapi.yml
  format: yaml
  label: Salesgraph Audit API
  slug: salesgraph-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesgraph/openapi/salesgraph-audit-api-openapi.yml
- filename: salesgraph-commands-api-openapi.yml
  format: yaml
  label: Salesgraph Commands API
  slug: salesgraph-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesgraph/openapi/salesgraph-commands-api-openapi.yml
- filename: salesgraph-runs-api-openapi.yml
  format: yaml
  label: Salesgraph Runs API
  slug: salesgraph-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesgraph/openapi/salesgraph-runs-api-openapi.yml
- filename: salesgraph-oms-api-openapi.yml
  format: yaml
  label: Salesgraph OMS API
  slug: salesgraph-oms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesgraph/openapi/salesgraph-oms-api-openapi.yml
- filename: salesgraph-status-api-openapi.yml
  format: yaml
  label: Salesgraph Status API
  slug: salesgraph-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesgraph/openapi/salesgraph-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: salesgraph.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 12:47:59 2027 GMT
  host: www.salesgraph.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 12:47:59 2027 GMT
  host: docs.salesgraph.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 12:47:59 2027 GMT
  host: salesgraph.com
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
name: Salesgraph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salesgraph, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Salesgraph
provider_slug: salesgraph
slug: salesgraph-domain-security
source_filename: salesgraph-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.salesgraph.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:47:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.salesgraph.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:47:59 2027 GMT\n  hsts: null\n- host: salesgraph.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:47:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: salesgraph.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salesgraph/security/salesgraph-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sales
- Revenue Automation
- Go-To-Market
- AI Agents
- MCP
- Sales Intelligence
- Competitive Intelligence
- Research
- Enterprise Sales
- A2A
---
