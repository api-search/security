---
api_specs:
- filename: prolific-aitaskbuilder-api-openapi.yml
  format: yaml
  label: Prolific aiTaskBuilder API
  slug: prolific-aitaskbuilder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-aitaskbuilder-api-openapi.yml
- filename: prolific-bonuses-api-openapi.yml
  format: yaml
  label: Prolific Bonuses API
  slug: prolific-bonuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-bonuses-api-openapi.yml
- filename: prolific-credentials-api-openapi.yml
  format: yaml
  label: Prolific Credentials API
  slug: prolific-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-credentials-api-openapi.yml
- filename: prolific-filters-api-openapi.yml
  format: yaml
  label: Prolific Filters API
  slug: prolific-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-filters-api-openapi.yml
- filename: prolific-invitations-api-openapi.yml
  format: yaml
  label: Prolific Invitations API
  slug: prolific-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-invitations-api-openapi.yml
- filename: prolific-messages-api-openapi.yml
  format: yaml
  label: Prolific Messages API
  slug: prolific-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-messages-api-openapi.yml
- filename: prolific-participantgroups-api-openapi.yml
  format: yaml
  label: Prolific Participant Groups API
  slug: prolific-participantgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-participantgroups-api-openapi.yml
- filename: prolific-projects-api-openapi.yml
  format: yaml
  label: Prolific Projects API
  slug: prolific-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-projects-api-openapi.yml
- filename: prolific-rewardrecommendations-api-openapi.yml
  format: yaml
  label: Prolific Reward Recommendations API
  slug: prolific-rewardrecommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-rewardrecommendations-api-openapi.yml
- filename: prolific-studies-api-openapi.yml
  format: yaml
  label: Prolific Studies API
  slug: prolific-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-studies-api-openapi.yml
- filename: prolific-submissionfeedbackupload-api-openapi.yml
  format: yaml
  label: Prolific Submission Feedback Upload API
  slug: prolific-submissionfeedbackupload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-submissionfeedbackupload-api-openapi.yml
- filename: prolific-submissions-api-openapi.yml
  format: yaml
  label: Prolific Submissions API
  slug: prolific-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-submissions-api-openapi.yml
- filename: prolific-surveys-api-openapi.yml
  format: yaml
  label: Prolific Surveys API
  slug: prolific-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-surveys-api-openapi.yml
- filename: prolific-users-api-openapi.yml
  format: yaml
  label: Prolific Users API
  slug: prolific-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-users-api-openapi.yml
- filename: prolific-webhooks-api-openapi.yml
  format: yaml
  label: Prolific Webhooks API
  slug: prolific-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-webhooks-api-openapi.yml
- filename: prolific-wellknownendpoints-api-openapi.yml
  format: yaml
  label: Prolific Well Known Endpoints API
  slug: prolific-wellknownendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-wellknownendpoints-api-openapi.yml
- filename: prolific-workspaces-api-openapi.yml
  format: yaml
  label: Prolific Workspaces API
  slug: prolific-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-workspaces-api-openapi.yml
- filename: prolific-filter-sets-api-openapi.yml
  format: yaml
  label: Prolific Filter Sets API
  slug: prolific-filter-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prolific/openapi/prolific-filter-sets-api-openapi.yml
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
  domain: prolific.com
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
  - notion
  - openai
hosts:
- cert_expires: Mar  3 04:47:22 2027 GMT
  host: www.prolific.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 10:36:05 2027 GMT
  host: docs.prolific.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Apr 25 11:39:57 2027 GMT
  host: api.prolific.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Prolific Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prolific, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Prolific
provider_slug: prolific
slug: prolific-domain-security
source_filename: prolific-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prolific.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:47:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.prolific.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:36:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.prolific.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 11:39:57 2027 GMT\n  hsts: null\ndomains:\n- domain: prolific.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prolific/security/prolific-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Human Data
- Research
- Participant Recruitment
- Surveys
- Human Feedback
- RLHF
- Data Collection
---
