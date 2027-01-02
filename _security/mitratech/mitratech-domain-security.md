---
api_specs:
- filename: mitratech-dashboard-api-openapi.yml
  format: yaml
  label: Mitratech Dashboard API
  slug: mitratech-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitratech/openapi/mitratech-dashboard-api-openapi.yml
- filename: mitratech-files-api-openapi.yml
  format: yaml
  label: Mitratech Files API
  slug: mitratech-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitratech/openapi/mitratech-files-api-openapi.yml
- filename: mitratech-gridconfigurations-api-openapi.yml
  format: yaml
  label: Mitratech Grid Configurations API
  slug: mitratech-gridconfigurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitratech/openapi/mitratech-gridconfigurations-api-openapi.yml
- filename: mitratech-templates-api-openapi.yml
  format: yaml
  label: Mitratech Templates API
  slug: mitratech-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitratech/openapi/mitratech-templates-api-openapi.yml
- filename: mitratech-users-api-openapi.yml
  format: yaml
  label: Mitratech Users API
  slug: mitratech-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitratech/openapi/mitratech-users-api-openapi.yml
- filename: mitratech-workflow-api-openapi.yml
  format: yaml
  label: Mitratech Workflow API
  slug: mitratech-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitratech/openapi/mitratech-workflow-api-openapi.yml
- filename: mitratech-workflows-api-openapi.yml
  format: yaml
  label: Mitratech Workflows API
  slug: mitratech-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitratech/openapi/mitratech-workflows-api-openapi.yml
- filename: mitratech-health-check-api-openapi.yml
  format: yaml
  label: Mitratech Health Check API
  slug: mitratech-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitratech/openapi/mitratech-health-check-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "comococa.com"
  - 0 issue "awstrust.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mitratech.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thinksmart.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 15:21:50 2027 GMT
  host: mitratech.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: success.mitratech.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 30 19:05:21 2027 GMT
  host: demo.tap.thinksmart.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mitratech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mitratech, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mitratech
provider_slug: mitratech
slug: mitratech-domain-security
source_filename: mitratech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mitratech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:21:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: success.mitratech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: demo.tap.thinksmart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 30 19:05:21 2027 GMT\n  hsts: null\ndomains:\n- domain: mitratech.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"comococa.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"comodoca.com\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: thinksmart.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mitratech/security/mitratech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal
- Legal Operations
- Enterprise Legal Management
- Matter Management
- Governance Risk and Compliance
- Compliance
- Workflow Automation
- Contract Lifecycle Management
- HR Compliance
- Risk Management
- Immigration
- OData
- MCP
---
