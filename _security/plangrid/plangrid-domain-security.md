---
api_specs:
- filename: plangrid-batch-api-openapi.yml
  format: yaml
  label: PlanGrid Batch API
  slug: plangrid-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-batch-api-openapi.yml
- filename: plangrid-me-api-openapi.yml
  format: yaml
  label: PlanGrid Me API
  slug: plangrid-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-me-api-openapi.yml
- filename: plangrid-oauth-api-openapi.yml
  format: yaml
  label: PlanGrid OAuth API
  slug: plangrid-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-oauth-api-openapi.yml
- filename: plangrid-projects-api-openapi.yml
  format: yaml
  label: PlanGrid Projects API
  slug: plangrid-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-projects-api-openapi.yml
- filename: plangrid-rate-limits-api-openapi.yml
  format: yaml
  label: PlanGrid Rate Limits API
  slug: plangrid-rate-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-rate-limits-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: autodesk.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plangrid.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb 25 17:43:42 2027 GMT
  host: construction.autodesk.com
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
- cert_expires: Jan 28 12:49:54 2027 GMT
  host: developer.plangrid.com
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
- cert_expires: May 30 23:59:59 2027 GMT
  host: io.plangrid.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PlanGrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlanGrid, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: PlanGrid
provider_slug: plangrid
slug: plangrid-domain-security
source_filename: plangrid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: construction.autodesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:43:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.plangrid.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:49:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: io.plangrid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: autodesk.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n\
  \  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: plangrid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plangrid/security/plangrid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Enterprise
- Construction
- Construction Technology
- Project Management
- Field Reports
- Documents
- RFIs
- REST API
- Autodesk
---
