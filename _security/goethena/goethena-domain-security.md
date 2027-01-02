---
api_specs:
- filename: goethena-learner-training-campaigns-api-openapi.yml
  format: yaml
  label: Goethena Learner Training Campaigns API
  slug: goethena-learner-training-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-learner-training-campaigns-api-openapi.yml
- filename: goethena-learner-training-modules-api-openapi.yml
  format: yaml
  label: Goethena Learner Training Modules API
  slug: goethena-learner-training-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-learner-training-modules-api-openapi.yml
- filename: goethena-learners-api-openapi.yml
  format: yaml
  label: Goethena Learners API
  slug: goethena-learners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-learners-api-openapi.yml
- filename: goethena-training-campaigns-api-openapi.yml
  format: yaml
  label: Goethena Training Campaigns API
  slug: goethena-training-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-training-campaigns-api-openapi.yml
- filename: goethena-webhooks-api-openapi.yml
  format: yaml
  label: Goethena Webhooks API
  slug: goethena-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goethena/openapi/goethena-webhooks-api-openapi.yml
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
  dnssec_validated: true
  domain: goethena.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - microsoft
  - openai
hosts:
- cert_expires: Feb 14 05:30:13 2027 GMT
  host: www.goethena.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.goethena.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ethena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ethena, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ethena
provider_slug: goethena
slug: goethena-domain-security
source_filename: goethena-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.goethena.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:30:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.goethena.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: goethena.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goethena/security/goethena-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Compliance
- Training
- Human Resources
- Ethics
- LMS
- AI Agents
- Governance
- Workforce
- Governance Risk and Compliance
- Workflows
- Webhook
---
