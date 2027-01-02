---
api_specs:
- filename: vim-access-token-retrieval-api-openapi.yml
  format: yaml
  label: Vim Access Token Retrieval API
  slug: vim-access-token-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-access-token-retrieval-api-openapi.yml
- filename: vim-applications-api-openapi.yml
  format: yaml
  label: Vim Applications API
  slug: vim-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-applications-api-openapi.yml
- filename: vim-appointments-api-openapi.yml
  format: yaml
  label: Vim Appointments API
  slug: vim-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-appointments-api-openapi.yml
- filename: vim-authentication-api-openapi.yml
  format: yaml
  label: Vim Authentication API
  slug: vim-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-authentication-api-openapi.yml
- filename: vim-chart-retrieval-api-openapi.yml
  format: yaml
  label: Vim Chart Retrieval API
  slug: vim-chart-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-chart-retrieval-api-openapi.yml
- filename: vim-get-patient-care-insights-api-openapi.yml
  format: yaml
  label: Vim Get Patient Care Insights API
  slug: vim-get-patient-care-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-get-patient-care-insights-api-openapi.yml
- filename: vim-invitations-api-openapi.yml
  format: yaml
  label: Vim Invitations API
  slug: vim-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-invitations-api-openapi.yml
- filename: vim-patient-care-insights-feedback-api-openapi.yml
  format: yaml
  label: Vim Patient Care Insights Feedback API
  slug: vim-patient-care-insights-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-patient-care-insights-feedback-api-openapi.yml
- filename: vim-patient-identification-api-openapi.yml
  format: yaml
  label: Vim Patient Identification API
  slug: vim-patient-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vim/openapi/vim-patient-identification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: getvim.com
  mta_sts: false
  mx: 7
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
  - notion
  - openai
  - slack
hosts:
- cert_expires: Mar 12 10:13:22 2027 GMT
  host: getvim.com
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
- cert_expires: Mar  3 22:31:44 2027 GMT
  host: docs.getvim.com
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
- cert_expires: Feb 18 23:14:09 2027 GMT
  host: api.getvim.com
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
name: Vim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vim, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Vim
provider_slug: vim
slug: vim-domain-security
source_filename: vim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getvim.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 10:13:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.getvim.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 22:31:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.getvim.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:14:09 2027 GMT\n  hsts: null\ndomains:\n- domain: getvim.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vim/security/vim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- United States
- Clinical AI
- EHR Integration
- Point of Care
- Interoperability
- Value-Based Care
- Care Gaps
- OAuth
- Authentication
---
