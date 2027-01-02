---
api_specs:
- filename: pensar-agentlogs-api-openapi.yml
  format: yaml
  label: Pensar Agent Logs API
  slug: pensar-agentlogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-agentlogs-api-openapi.yml
- filename: pensar-applications-api-openapi.yml
  format: yaml
  label: Pensar Applications API
  slug: pensar-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-applications-api-openapi.yml
- filename: pensar-auth-api-openapi.yml
  format: yaml
  label: Pensar Auth API
  slug: pensar-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-auth-api-openapi.yml
- filename: pensar-domains-api-openapi.yml
  format: yaml
  label: Pensar Domains API
  slug: pensar-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-domains-api-openapi.yml
- filename: pensar-endpoints-api-openapi.yml
  format: yaml
  label: Pensar Endpoints API
  slug: pensar-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-endpoints-api-openapi.yml
- filename: pensar-fixes-api-openapi.yml
  format: yaml
  label: Pensar Fixes API
  slug: pensar-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-fixes-api-openapi.yml
- filename: pensar-incidents-api-openapi.yml
  format: yaml
  label: Pensar Incidents API
  slug: pensar-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-incidents-api-openapi.yml
- filename: pensar-issues-api-openapi.yml
  format: yaml
  label: Pensar Issues API
  slug: pensar-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-issues-api-openapi.yml
- filename: pensar-knowledgebase-api-openapi.yml
  format: yaml
  label: Pensar Knowledge Base API
  slug: pensar-knowledgebase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-knowledgebase-api-openapi.yml
- filename: pensar-pentests-api-openapi.yml
  format: yaml
  label: Pensar Pentests API
  slug: pensar-pentests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-pentests-api-openapi.yml
- filename: pensar-remediations-api-openapi.yml
  format: yaml
  label: Pensar Remediations API
  slug: pensar-remediations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-remediations-api-openapi.yml
- filename: pensar-topology-api-openapi.yml
  format: yaml
  label: Pensar Topology API
  slug: pensar-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-topology-api-openapi.yml
- filename: pensar-webhookendpoints-api-openapi.yml
  format: yaml
  label: Pensar Webhook Endpoints API
  slug: pensar-webhookendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-webhookendpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pensar.dev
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
  - notion
  - openai
hosts:
- cert_expires: Feb 19 03:18:42 2027 GMT
  host: pensar.dev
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
name: Pensar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pensar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pensar
provider_slug: pensar
slug: pensar-domain-security
source_filename: pensar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pensar.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:18:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pensar.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pensar/security/pensar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Penetration Testing
- Application Security
- Offensive Security
- AI Agents
- Vulnerability Management
- DevSecOps
---
