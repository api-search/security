---
api_specs:
- filename: leena-ai-analytics-api-openapi.yml
  format: yaml
  label: Leena AI Analytics API
  slug: leena-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leena-ai/openapi/leena-ai-analytics-api-openapi.yml
- filename: leena-ai-aop-api-openapi.yml
  format: yaml
  label: Leena AI AOP API
  slug: leena-ai-aop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leena-ai/openapi/leena-ai-aop-api-openapi.yml
- filename: leena-ai-audit-logs-api-openapi.yml
  format: yaml
  label: Leena AI Audit Logs API
  slug: leena-ai-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leena-ai/openapi/leena-ai-audit-logs-api-openapi.yml
- filename: leena-ai-authentication-api-openapi.yml
  format: yaml
  label: Leena AI Authentication API
  slug: leena-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leena-ai/openapi/leena-ai-authentication-api-openapi.yml
- filename: leena-ai-knowledge-articles-api-openapi.yml
  format: yaml
  label: Leena AI Knowledge Articles API
  slug: leena-ai-knowledge-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leena-ai/openapi/leena-ai-knowledge-articles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: leena.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: leena.ai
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
- cert_expires: Feb  6 01:37:18 2027 GMT
  host: docs.leena.ai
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
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: us-east-1-aic.leena.ai
  hsts: null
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
name: Leena AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leena AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Leena AI
provider_slug: leena-ai
slug: leena-ai-domain-security
source_filename: leena-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leena.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.leena.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 01:37:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: us-east-1-aic.leena.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: leena.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild\
  \ \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leena-ai/security/leena-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Enterprise Software
- Human Resources
- ITSM
- Employee Experience
- Workflow Automation
- Conversational AI
- MCP
- Knowledge Management
---
