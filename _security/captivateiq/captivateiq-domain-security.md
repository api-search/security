---
api_specs:
- filename: captivateiq-attribute-worksheets-api-openapi.yml
  format: yaml
  label: CaptivateIQ Attribute Worksheets API
  slug: captivateiq-attribute-worksheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-attribute-worksheets-api-openapi.yml
- filename: captivateiq-audit-logs-api-openapi.yml
  format: yaml
  label: CaptivateIQ Audit Logs API
  slug: captivateiq-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-audit-logs-api-openapi.yml
- filename: captivateiq-commission-plans-api-openapi.yml
  format: yaml
  label: CaptivateIQ Commission Plans API
  slug: captivateiq-commission-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-commission-plans-api-openapi.yml
- filename: captivateiq-dashboards-api-openapi.yml
  format: yaml
  label: CaptivateIQ Dashboards API
  slug: captivateiq-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-dashboards-api-openapi.yml
- filename: captivateiq-data-workbooks-api-openapi.yml
  format: yaml
  label: CaptivateIQ Data Workbooks API
  slug: captivateiq-data-workbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-data-workbooks-api-openapi.yml
- filename: captivateiq-data-worksheets-api-openapi.yml
  format: yaml
  label: CaptivateIQ Data Worksheets API
  slug: captivateiq-data-worksheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-data-worksheets-api-openapi.yml
- filename: captivateiq-employee-assumptions-api-openapi.yml
  format: yaml
  label: CaptivateIQ Employee Assumptions API
  slug: captivateiq-employee-assumptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-employee-assumptions-api-openapi.yml
- filename: captivateiq-employees-api-openapi.yml
  format: yaml
  label: CaptivateIQ Employees API
  slug: captivateiq-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-employees-api-openapi.yml
- filename: captivateiq-hierarchies-api-openapi.yml
  format: yaml
  label: CaptivateIQ Hierarchies API
  slug: captivateiq-hierarchies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-hierarchies-api-openapi.yml
- filename: captivateiq-jobs-api-openapi.yml
  format: yaml
  label: CaptivateIQ Jobs API
  slug: captivateiq-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-jobs-api-openapi.yml
- filename: captivateiq-metadata-api-openapi.yml
  format: yaml
  label: CaptivateIQ Metadata API
  slug: captivateiq-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-metadata-api-openapi.yml
- filename: captivateiq-payouts-api-openapi.yml
  format: yaml
  label: CaptivateIQ Payouts API
  slug: captivateiq-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-payouts-api-openapi.yml
- filename: captivateiq-report-models-api-openapi.yml
  format: yaml
  label: CaptivateIQ Report Models API
  slug: captivateiq-report-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-report-models-api-openapi.yml
- filename: captivateiq-transformation-worksheets-api-openapi.yml
  format: yaml
  label: CaptivateIQ Transformation Worksheets API
  slug: captivateiq-transformation-worksheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-transformation-worksheets-api-openapi.yml
- filename: captivateiq-uploads-api-openapi.yml
  format: yaml
  label: CaptivateIQ Uploads API
  slug: captivateiq-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-uploads-api-openapi.yml
- filename: captivateiq-users-api-openapi.yml
  format: yaml
  label: CaptivateIQ Users API
  slug: captivateiq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captivateiq/openapi/captivateiq-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: captivateiq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar  9 18:22:12 2027 GMT
  host: www.captivateiq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 19:44:46 2027 GMT
  host: developers.captivateiq.com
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
- cert_expires: Feb 17 21:14:12 2027 GMT
  host: api.captivateiq.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: CaptivateIQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CaptivateIQ, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CaptivateIQ
provider_slug: captivateiq
slug: captivateiq-domain-security
source_filename: captivateiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.captivateiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 18:22:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.captivateiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:44:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.captivateiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:14:12 2027 GMT\n  hsts: null\ndomains:\n- domain: captivateiq.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/captivateiq/security/captivateiq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cloud Saas
- Sales Commissions
- Incentive Compensation Management
- Sales Performance Management
- Revenue Operations
- Finance
- Payouts
- Commission Plans
- Sales Compensation
---
