---
api_specs:
- filename: langgraph-agent-connections-v2-api-openapi.yml
  format: yaml
  label: LangGraph Agent Connections (v2) API
  slug: langgraph-agent-connections-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langgraph/openapi/langgraph-agent-connections-v2-api-openapi.yml
- filename: langgraph-auth-service-v2-api-openapi.yml
  format: yaml
  label: LangGraph Auth Service (v2) API
  slug: langgraph-auth-service-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langgraph/openapi/langgraph-auth-service-v2-api-openapi.yml
- filename: langgraph-deployments-v2-api-openapi.yml
  format: yaml
  label: LangGraph Deployments (v2) API
  slug: langgraph-deployments-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langgraph/openapi/langgraph-deployments-v2-api-openapi.yml
- filename: langgraph-integrations-v1-api-openapi.yml
  format: yaml
  label: LangGraph Integrations (v1) API
  slug: langgraph-integrations-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langgraph/openapi/langgraph-integrations-v1-api-openapi.yml
- filename: langgraph-listeners-v2-api-openapi.yml
  format: yaml
  label: LangGraph Listeners (v2) API
  slug: langgraph-listeners-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langgraph/openapi/langgraph-listeners-v2-api-openapi.yml
- filename: langgraph-integrations-v2-api-openapi.yml
  format: yaml
  label: LangGraph Integrations (v2) API
  slug: langgraph-integrations-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langgraph/openapi/langgraph-integrations-v2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: langchain.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 06:10:14 2027 GMT
  host: www.langchain.com
  hsts: false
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
- cert_expires: Mar  8 22:03:31 2027 GMT
  host: docs.langchain.com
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
- cert_expires: Mar  9 14:46:46 2027 GMT
  host: api.host.langchain.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LangGraph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LangGraph, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: LangGraph
provider_slug: langgraph
slug: langgraph-domain-security
source_filename: langgraph-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.langchain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 06:10:14 2027 GMT\n  hsts: false\n- host: docs.langchain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 22:03:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.host.langchain.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:46:46 2027 GMT\n  hsts: null\ndomains:\n- domain: langchain.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/langgraph/security/langgraph-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Agents
- Artificial Intelligence
- LLM
- Workflows
- Orchestration
---
