---
api_specs:
- filename: kataai-auth-api-openapi.yml
  format: yaml
  label: Kata.ai Auth API
  slug: kataai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kataai/openapi/kataai-auth-api-openapi.yml
- filename: kataai-bots-api-openapi.yml
  format: yaml
  label: Kata.ai Bots API
  slug: kataai-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kataai/openapi/kataai-bots-api-openapi.yml
- filename: kataai-channels-api-openapi.yml
  format: yaml
  label: Kata.ai Channels API
  slug: kataai-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kataai/openapi/kataai-channels-api-openapi.yml
- filename: kataai-deployments-api-openapi.yml
  format: yaml
  label: Kata.ai Deployments API
  slug: kataai-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kataai/openapi/kataai-deployments-api-openapi.yml
- filename: kataai-environments-api-openapi.yml
  format: yaml
  label: Kata.ai Environments API
  slug: kataai-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kataai/openapi/kataai-environments-api-openapi.yml
- filename: kataai-nlu-api-openapi.yml
  format: yaml
  label: Kata.ai NLU API
  slug: kataai-nlu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kataai/openapi/kataai-nlu-api-openapi.yml
- filename: kataai-prediction-api-openapi.yml
  format: yaml
  label: Kata.ai Prediction API
  slug: kataai-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kataai/openapi/kataai-prediction-api-openapi.yml
- filename: kataai-projects-api-openapi.yml
  format: yaml
  label: Kata.ai Projects API
  slug: kataai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kataai/openapi/kataai-projects-api-openapi.yml
- filename: kataai-teams-api-openapi.yml
  format: yaml
  label: Kata.ai Teams API
  slug: kataai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kataai/openapi/kataai-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "usertrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: kata.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 24 14:10:42 2027 GMT
  host: kata.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 17:03:58 2027 GMT
  host: docs.kata.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 14:31:31 2027 GMT
  host: api.kata.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kata.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kata.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Kata.ai
provider_slug: kataai
slug: kataai-domain-security
source_filename: kataai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 14:10:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.kata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:03:58 2027 GMT\n  hsts: false\n- host: api.kata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 14:31:31 2027 GMT\n  hsts: null\ndomains:\n- domain: kata.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"usertrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kataai/security/kataai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Conversational AI
- Chatbots
- AI Agents
- Natural Language Understanding
- Customer Experience
- Messaging
- Indonesia
- Bots
---
