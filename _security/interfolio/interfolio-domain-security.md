---
api_specs:
- filename: interfolio-activities-api-openapi.yml
  format: yaml
  label: Interfolio Activities API
  slug: interfolio-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-activities-api-openapi.yml
- filename: interfolio-activity-classifications-api-openapi.yml
  format: yaml
  label: Interfolio Activity Classifications API
  slug: interfolio-activity-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-activity-classifications-api-openapi.yml
- filename: interfolio-activity-input-api-openapi.yml
  format: yaml
  label: Interfolio Activity Input API
  slug: interfolio-activity-input-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-activity-input-api-openapi.yml
- filename: interfolio-courses-api-openapi.yml
  format: yaml
  label: Interfolio Courses API
  slug: interfolio-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-courses-api-openapi.yml
- filename: interfolio-download-attachments-api-openapi.yml
  format: yaml
  label: Interfolio Download Attachments API
  slug: interfolio-download-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-download-attachments-api-openapi.yml
- filename: interfolio-emails-api-openapi.yml
  format: yaml
  label: Interfolio Emails API
  slug: interfolio-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-emails-api-openapi.yml
- filename: interfolio-evaluations-api-openapi.yml
  format: yaml
  label: Interfolio Evaluations API
  slug: interfolio-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-evaluations-api-openapi.yml
- filename: interfolio-faculty-classifications-api-openapi.yml
  format: yaml
  label: Interfolio Faculty Classifications API
  slug: interfolio-faculty-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-faculty-classifications-api-openapi.yml
- filename: interfolio-faq-api-openapi.yml
  format: yaml
  label: Interfolio FAQ API
  slug: interfolio-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-faq-api-openapi.yml
- filename: interfolio-permissions-api-openapi.yml
  format: yaml
  label: Interfolio Permissions API
  slug: interfolio-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-permissions-api-openapi.yml
- filename: interfolio-sections-api-openapi.yml
  format: yaml
  label: Interfolio Sections API
  slug: interfolio-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-sections-api-openapi.yml
- filename: interfolio-sso-api-openapi.yml
  format: yaml
  label: Interfolio SSO API
  slug: interfolio-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-sso-api-openapi.yml
- filename: interfolio-terms-api-openapi.yml
  format: yaml
  label: Interfolio Terms API
  slug: interfolio-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-terms-api-openapi.yml
- filename: interfolio-units-api-openapi.yml
  format: yaml
  label: Interfolio Units API
  slug: interfolio-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-units-api-openapi.yml
- filename: interfolio-user-data-api-openapi.yml
  format: yaml
  label: Interfolio User Data API
  slug: interfolio-user-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-user-data-api-openapi.yml
- filename: interfolio-users-api-openapi.yml
  format: yaml
  label: Interfolio Users API
  slug: interfolio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-users-api-openapi.yml
- filename: interfolio-vitas-api-openapi.yml
  format: yaml
  label: Interfolio Vitas API
  slug: interfolio-vitas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfolio/openapi/interfolio-vitas-api-openapi.yml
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
  domain: interfolio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 23 05:38:38 2027 GMT
  host: www.interfolio.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 05:38:38 2027 GMT
  host: interfolio.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 18:55:20 2027 GMT
  host: logic.interfolio.com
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
name: Interfolio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Interfolio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Interfolio
provider_slug: interfolio
slug: interfolio-domain-security
source_filename: interfolio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.interfolio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 05:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: interfolio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 05:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: logic.interfolio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:55:20 2027 GMT\n  hsts: null\ndomains:\n- domain: interfolio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/interfolio/security/interfolio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Education
- Higher Education
- Faculty Information System
- Faculty Activity Reporting
- Review Promotion Tenure
- Academic
- Research
---
