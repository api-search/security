---
api_specs:
- filename: sage-hr-documents-api-openapi.yml
  format: yaml
  label: Sage HR Documents API
  slug: sage-hr-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-documents-api-openapi.yml
- filename: sage-hr-employee-api-openapi.yml
  format: yaml
  label: Sage HR Employee API
  slug: sage-hr-employee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-employee-api-openapi.yml
- filename: sage-hr-integrations-api-openapi.yml
  format: yaml
  label: Sage HR Integrations API
  slug: sage-hr-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-integrations-api-openapi.yml
- filename: sage-hr-kit-days-api-openapi.yml
  format: yaml
  label: Sage HR KIT days API
  slug: sage-hr-kit-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-kit-days-api-openapi.yml
- filename: sage-hr-leave-management-api-openapi.yml
  format: yaml
  label: Sage HR Leave management API
  slug: sage-hr-leave-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-leave-management-api-openapi.yml
- filename: sage-hr-offboarding-api-openapi.yml
  format: yaml
  label: Sage HR Offboarding API
  slug: sage-hr-offboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-offboarding-api-openapi.yml
- filename: sage-hr-onboarding-api-openapi.yml
  format: yaml
  label: Sage HR Onboarding API
  slug: sage-hr-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-onboarding-api-openapi.yml
- filename: sage-hr-performance-api-openapi.yml
  format: yaml
  label: Sage HR Performance API
  slug: sage-hr-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-performance-api-openapi.yml
- filename: sage-hr-policies-api-openapi.yml
  format: yaml
  label: Sage HR Policies API
  slug: sage-hr-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-policies-api-openapi.yml
- filename: sage-hr-positions-api-openapi.yml
  format: yaml
  label: Sage HR Positions API
  slug: sage-hr-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-positions-api-openapi.yml
- filename: sage-hr-recruitment-api-openapi.yml
  format: yaml
  label: Sage HR Recruitment API
  slug: sage-hr-recruitment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-recruitment-api-openapi.yml
- filename: sage-hr-teams-api-openapi.yml
  format: yaml
  label: Sage HR Teams API
  slug: sage-hr-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-teams-api-openapi.yml
- filename: sage-hr-terminations-reasons-api-openapi.yml
  format: yaml
  label: Sage HR Terminations reasons API
  slug: sage-hr-terminations-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-terminations-reasons-api-openapi.yml
- filename: sage-hr-timesheets-api-openapi.yml
  format: yaml
  label: Sage HR Timesheets API
  slug: sage-hr-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sage-hr/openapi/sage-hr-timesheets-api-openapi.yml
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
  domain: sage.hr
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sage.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - webex
hosts:
- cert_expires: Feb 27 17:01:14 2027 GMT
  host: sage.hr
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: www.sage.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 17:01:14 2027 GMT
  host: apidoc.sage.hr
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
name: Sage HR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sage HR, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sage HR
provider_slug: sage-hr
slug: sage-hr-domain-security
source_filename: sage-hr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sage.hr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 17:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.sage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: apidoc.sage.hr\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 17:01:14 2027 GMT\n  hsts: null\ndomains:\n- domain: sage.hr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sage.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sage-hr/security/sage-hr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- People
- Small Business
- Leave Management
- Recruiting
- Performance
- Timesheets
- Onboarding
---
