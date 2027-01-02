---
api_specs:
- filename: spektr-action-api-api-openapi.yml
  format: yaml
  label: Spektr Action API
  slug: spektr-action-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-action-api-api-openapi.yml
- filename: spektr-events-api-api-openapi.yml
  format: yaml
  label: Spektr Events API
  slug: spektr-events-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-events-api-api-openapi.yml
- filename: spektr-execution-api-api-openapi.yml
  format: yaml
  label: Spektr Execution API
  slug: spektr-execution-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-execution-api-api-openapi.yml
- filename: spektr-import-api-api-openapi.yml
  format: yaml
  label: Spektr Import API
  slug: spektr-import-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-import-api-api-openapi.yml
- filename: spektr-orchestration-api-api-openapi.yml
  format: yaml
  label: Spektr Orchestration API
  slug: spektr-orchestration-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-orchestration-api-api-openapi.yml
- filename: spektr-records-api-api-openapi.yml
  format: yaml
  label: Spektr Records API
  slug: spektr-records-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-records-api-api-openapi.yml
- filename: spektr-transaction-definitions-api-openapi.yml
  format: yaml
  label: Spektr Transaction Definitions API
  slug: spektr-transaction-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-transaction-definitions-api-openapi.yml
- filename: spektr-transactions-api-openapi.yml
  format: yaml
  label: Spektr Transactions API
  slug: spektr-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-transactions-api-openapi.yml
- filename: spektr-workspace-fields-api-api-openapi.yml
  format: yaml
  label: Spektr Workspace Fields API
  slug: spektr-workspace-fields-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-workspace-fields-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spektr.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 10 12:36:04 2027 GMT
  host: spektr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: spektr.readme.io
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
- cert_expires: May  4 23:59:59 2027 GMT
  host: ingest.spektr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spektr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spektr, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spektr
provider_slug: spektr
slug: spektr-domain-security
source_filename: spektr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spektr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:36:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: spektr.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ingest.spektr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: spektr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spektr/security/spektr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compliance
- RegTech
- KYB
- KYC
- Onboarding
- Transaction Monitoring
- Financial Services
- Artificial Intelligence
- Enterprise
---
