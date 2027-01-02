---
api_specs:
- filename: cookiy-ai-quant-surveys-api-openapi.yml
  format: yaml
  label: Cookiy AI Quant Surveys API
  slug: cookiy-ai-quant-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-quant-surveys-api-openapi.yml
- filename: cookiy-ai-studies-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies API
  slug: cookiy-ai-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-api-openapi.yml
- filename: cookiy-ai-studies-checkout-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Checkout API
  slug: cookiy-ai-studies-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-checkout-api-openapi.yml
- filename: cookiy-ai-studies-discussion-guide-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Discussion Guide API
  slug: cookiy-ai-studies-discussion-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-discussion-guide-api-openapi.yml
- filename: cookiy-ai-studies-interviews-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Interviews API
  slug: cookiy-ai-studies-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-interviews-api-openapi.yml
- filename: cookiy-ai-studies-recruit-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Recruit API
  slug: cookiy-ai-studies-recruit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-recruit-api-openapi.yml
- filename: cookiy-ai-studies-report-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Report API
  slug: cookiy-ai-studies-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-report-api-openapi.yml
- filename: cookiy-ai-studies-synthetic-interview-api-openapi.yml
  format: yaml
  label: Cookiy AI Studies / Synthetic Interview API
  slug: cookiy-ai-studies-synthetic-interview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-studies-synthetic-interview-api-openapi.yml
- filename: cookiy-ai-user-api-openapi.yml
  format: yaml
  label: Cookiy AI User API
  slug: cookiy-ai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cookiy-ai/openapi/cookiy-ai-user-api-openapi.yml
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
  domain: cookiy.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: cookiy.ai
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 03:15:26 2027 GMT
  host: s-api.cookiy.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 03:15:26 2027 GMT
  host: preview-api.cookiy.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cookiy AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cookiy AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cookiy AI
provider_slug: cookiy-ai
slug: cookiy-ai-domain-security
source_filename: cookiy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cookiy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: s-api.cookiy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:15:26 2027 GMT\n  hsts: null\n- host: preview-api.cookiy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:15:26 2027 GMT\n  hsts: null\ndomains:\n- domain: cookiy.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cookiy-ai/security/cookiy-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- User Research
- AI Interviews
- Surveys
- Market Research
- Participant Recruitment
- Qualitative Research
- Agent Skills
- AI Agents
---
