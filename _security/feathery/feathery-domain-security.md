---
api_specs:
- filename: feathery-account-api-openapi.yml
  format: yaml
  label: Feathery Account API
  slug: feathery-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feathery/openapi/feathery-account-api-openapi.yml
- filename: feathery-data-hubs-api-openapi.yml
  format: yaml
  label: Feathery Data Hubs API
  slug: feathery-data-hubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feathery/openapi/feathery-data-hubs-api-openapi.yml
- filename: feathery-document-intelligence-api-openapi.yml
  format: yaml
  label: Feathery Document Intelligence API
  slug: feathery-document-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feathery/openapi/feathery-document-intelligence-api-openapi.yml
- filename: feathery-document-templates-api-openapi.yml
  format: yaml
  label: Feathery Document Templates API
  slug: feathery-document-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feathery/openapi/feathery-document-templates-api-openapi.yml
- filename: feathery-end-users-api-openapi.yml
  format: yaml
  label: Feathery End Users API
  slug: feathery-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feathery/openapi/feathery-end-users-api-openapi.yml
- filename: feathery-forms-api-openapi.yml
  format: yaml
  label: Feathery Forms API
  slug: feathery-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feathery/openapi/feathery-forms-api-openapi.yml
- filename: feathery-hidden-fields-api-openapi.yml
  format: yaml
  label: Feathery Hidden Fields API
  slug: feathery-hidden-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feathery/openapi/feathery-hidden-fields-api-openapi.yml
- filename: feathery-logs-api-openapi.yml
  format: yaml
  label: Feathery Logs API
  slug: feathery-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feathery/openapi/feathery-logs-api-openapi.yml
- filename: feathery-workspaces-api-openapi.yml
  format: yaml
  label: Feathery Workspaces API
  slug: feathery-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feathery/openapi/feathery-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: feathery.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Jan 28 19:57:52 2027 GMT
  host: www.feathery.io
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
- cert_expires: Feb 11 01:13:52 2027 GMT
  host: api-docs.feathery.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: api.feathery.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Feathery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Feathery, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Feathery
provider_slug: feathery
slug: feathery-domain-security
source_filename: feathery-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.feathery.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:57:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.feathery.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:13:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.feathery.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: feathery.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n \
  \ dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feathery/security/feathery-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Forms
- Form Builder
- Multi-Step Forms
- Document Intelligence
- Artificial Intelligence
- Financial Services
- Insurance
- Wealth Management
- E-Signature
- Workflows
- Data Intake
- Submissions
- Payments
- Authentication
---
