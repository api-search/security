---
api_specs:
- filename: make-ai-agents-api-openapi.yml
  format: yaml
  label: Make AI Agents API
  slug: make-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make/openapi/make-ai-agents-api-openapi.yml
- filename: make-scenario-execution-api-openapi.yml
  format: yaml
  label: Make Scenario Execution API
  slug: make-scenario-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make/openapi/make-scenario-execution-api-openapi.yml
- filename: make-scenario-variables-api-openapi.yml
  format: yaml
  label: Make Scenario Variables API
  slug: make-scenario-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make/openapi/make-scenario-variables-api-openapi.yml
- filename: make-scenarios-api-openapi.yml
  format: yaml
  label: Make Scenarios API
  slug: make-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/make/openapi/make-scenarios-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "trust-provider.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: make.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Mar 17 03:43:17 2027 GMT
  host: www.make.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 12:58:17 2027 GMT
  host: developers.make.com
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
- cert_expires: Jan 23 11:14:43 2027 GMT
  host: us1.make.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Make Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Make, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Make
provider_slug: make
slug: make-domain-security
source_filename: make-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.make.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 03:43:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.make.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 12:58:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: us1.make.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 11:14:43 2027 GMT\n  hsts: null\ndomains:\n- domain: make.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"trust-provider.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n \
  \ - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/make/security/make-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Integration
- iPaaS
- No-Code
- Scenarios
- Workflows
- Workflow Automation
---
