---
api_specs:
- filename: submittable-assignments-api-openapi.yml
  format: yaml
  label: Submittable Assignments API
  slug: submittable-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-assignments-api-openapi.yml
- filename: submittable-entries-api-openapi.yml
  format: yaml
  label: Submittable Entries API
  slug: submittable-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-entries-api-openapi.yml
- filename: submittable-funds-api-openapi.yml
  format: yaml
  label: Submittable Funds API
  slug: submittable-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-funds-api-openapi.yml
- filename: submittable-labels-api-openapi.yml
  format: yaml
  label: Submittable Labels API
  slug: submittable-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-labels-api-openapi.yml
- filename: submittable-messaging-api-openapi.yml
  format: yaml
  label: Submittable Messaging API
  slug: submittable-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-messaging-api-openapi.yml
- filename: submittable-payments-api-openapi.yml
  format: yaml
  label: Submittable Payments API
  slug: submittable-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-payments-api-openapi.yml
- filename: submittable-projects-api-openapi.yml
  format: yaml
  label: Submittable Projects API
  slug: submittable-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-projects-api-openapi.yml
- filename: submittable-submissions-api-openapi.yml
  format: yaml
  label: Submittable Submissions API
  slug: submittable-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-submissions-api-openapi.yml
- filename: submittable-teams-api-openapi.yml
  format: yaml
  label: Submittable Teams API
  slug: submittable-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-teams-api-openapi.yml
- filename: submittable-users-api-openapi.yml
  format: yaml
  label: Submittable Users API
  slug: submittable-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/submittable/openapi/submittable-users-api-openapi.yml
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
  domain: submittable.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Jan 17 21:30:00 2027 GMT
  host: www.submittable.com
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
- cert_expires: Jun 17 18:41:27 2027 GMT
  host: submittable-api.submittable.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Submittable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Submittable, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Submittable
provider_slug: submittable
slug: submittable-domain-security
source_filename: submittable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.submittable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:30:00 2027 GMT\n  hsts: null\n- host: submittable-api.submittable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 17 18:41:27 2027 GMT\n  hsts: null\ndomains:\n- domain: submittable.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/submittable/security/submittable-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Submission Management
- Grants Management
- Application
- Forms
- Non-Profit
- Corporate Social Responsibility
- Workflows
---
