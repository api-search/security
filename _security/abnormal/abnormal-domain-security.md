---
api_specs:
- filename: abnormal-ai-security-mailbox-formerly-known-as-abuse-mailbox-api-openapi.yml
  format: yaml
  label: Abnormal AI AI Security Mailbox (formerly known as Abuse Mailbox) API
  slug: abnormal-ai-security-mailbox-formerly-known-as-abuse-mailbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-ai-security-mailbox-formerly-known-as-abuse-mailbox-api-openapi.yml
- filename: abnormal-audit-logs-api-openapi.yml
  format: yaml
  label: Abnormal AI Audit Logs API
  slug: abnormal-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-audit-logs-api-openapi.yml
- filename: abnormal-cases-api-openapi.yml
  format: yaml
  label: Abnormal AI Cases API
  slug: abnormal-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-cases-api-openapi.yml
- filename: abnormal-dashboard-aggregations-api-openapi.yml
  format: yaml
  label: Abnormal AI Dashboard Aggregations API
  slug: abnormal-dashboard-aggregations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-dashboard-aggregations-api-openapi.yml
- filename: abnormal-detection360-api-openapi.yml
  format: yaml
  label: Abnormal AI Detection360 API
  slug: abnormal-detection360-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-detection360-api-openapi.yml
- filename: abnormal-employee-insights-api-openapi.yml
  format: yaml
  label: Abnormal AI Employee Insights API
  slug: abnormal-employee-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-employee-insights-api-openapi.yml
- filename: abnormal-messages-api-openapi.yml
  format: yaml
  label: Abnormal AI Messages API
  slug: abnormal-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-messages-api-openapi.yml
- filename: abnormal-resources-api-openapi.yml
  format: yaml
  label: Abnormal AI Resources API
  slug: abnormal-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-resources-api-openapi.yml
- filename: abnormal-roles-api-openapi.yml
  format: yaml
  label: Abnormal AI Roles API
  slug: abnormal-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-roles-api-openapi.yml
- filename: abnormal-search-and-respond-api-openapi.yml
  format: yaml
  label: Abnormal AI Search and Respond API
  slug: abnormal-search-and-respond-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-search-and-respond-api-openapi.yml
- filename: abnormal-security-settings-api-openapi.yml
  format: yaml
  label: Abnormal AI Security Settings API
  slug: abnormal-security-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-security-settings-api-openapi.yml
- filename: abnormal-spm-api-openapi.yml
  format: yaml
  label: Abnormal AI SPM API
  slug: abnormal-spm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-spm-api-openapi.yml
- filename: abnormal-threats-api-openapi.yml
  format: yaml
  label: Abnormal AI Threats API
  slug: abnormal-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-threats-api-openapi.yml
- filename: abnormal-tokens-api-openapi.yml
  format: yaml
  label: Abnormal AI Tokens API
  slug: abnormal-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-tokens-api-openapi.yml
- filename: abnormal-url-rewrite-api-openapi.yml
  format: yaml
  label: Abnormal AI URL Rewrite API
  slug: abnormal-url-rewrite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-url-rewrite-api-openapi.yml
- filename: abnormal-users-api-openapi.yml
  format: yaml
  label: Abnormal AI Users API
  slug: abnormal-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-users-api-openapi.yml
- filename: abnormal-vendors-api-openapi.yml
  format: yaml
  label: Abnormal AI Vendors API
  slug: abnormal-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abnormal/openapi/abnormal-vendors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abnormal.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - google
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swaggerhub.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: abnormal.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: app.swaggerhub.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 01:28:43 2027 GMT
  host: api.abnormalplatform.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Abnormal AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abnormal AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Abnormal AI
provider_slug: abnormal
slug: abnormal-domain-security
source_filename: abnormal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abnormal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.swaggerhub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\n- host: api.abnormalplatform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 01:28:43 2027 GMT\n  hsts: null\ndomains:\n- domain: abnormal.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: true\n\
  \  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: swaggerhub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abnormal/security/abnormal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Email Security
- Cybersecurity
- Threat Intelligence
- Artificial Intelligence
- SOAR
- Identity
- Compliance
- Account Takeover
- Behavioral AI
- SaaS Security
- Phishing
- BEC
---
