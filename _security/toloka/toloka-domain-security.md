---
api_specs:
- filename: toloka-assignments-api-openapi.yml
  format: yaml
  label: Toloka Assignments API
  slug: toloka-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-assignments-api-openapi.yml
- filename: toloka-attachments-api-openapi.yml
  format: yaml
  label: Toloka Attachments API
  slug: toloka-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-attachments-api-openapi.yml
- filename: toloka-operations-api-openapi.yml
  format: yaml
  label: Toloka Operations API
  slug: toloka-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-operations-api-openapi.yml
- filename: toloka-pools-api-openapi.yml
  format: yaml
  label: Toloka Pools API
  slug: toloka-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-pools-api-openapi.yml
- filename: toloka-projects-api-openapi.yml
  format: yaml
  label: Toloka Projects API
  slug: toloka-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-projects-api-openapi.yml
- filename: toloka-skills-api-openapi.yml
  format: yaml
  label: Toloka Skills API
  slug: toloka-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-skills-api-openapi.yml
- filename: toloka-task-suites-api-openapi.yml
  format: yaml
  label: Toloka Task Suites API
  slug: toloka-task-suites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-task-suites-api-openapi.yml
- filename: toloka-tasks-api-openapi.yml
  format: yaml
  label: Toloka Tasks API
  slug: toloka-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-tasks-api-openapi.yml
- filename: toloka-training-api-openapi.yml
  format: yaml
  label: Toloka Training API
  slug: toloka-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-training-api-openapi.yml
- filename: toloka-user-bonuses-api-openapi.yml
  format: yaml
  label: Toloka User Bonuses API
  slug: toloka-user-bonuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-user-bonuses-api-openapi.yml
- filename: toloka-user-restrictions-api-openapi.yml
  format: yaml
  label: Toloka User Restrictions API
  slug: toloka-user-restrictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-user-restrictions-api-openapi.yml
- filename: toloka-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Toloka Webhook Subscriptions API
  slug: toloka-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toloka/openapi/toloka-webhook-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: toloka.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - slack
  - stripe
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: toloka.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 01:52:56 2027 GMT
  host: toloka.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.toloka.ai
  https: false
  https_record:
    present: false
- cert_expires: Feb 15 04:25:05 2027 GMT
  host: toloka.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Toloka Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toloka, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Toloka
provider_slug: toloka
slug: toloka-domain-security
source_filename: toloka-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toloka.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 01:52:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.toloka.ai\n  https_record:\n    present: false\n  https: false\n- host: toloka.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:25:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: toloka.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: toloka.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toloka/security/toloka-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Labeling
- Crowdsourcing
- Human-in-the-loop
- Training Data
- Artificial Intelligence
---
