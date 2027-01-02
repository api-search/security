---
api_specs:
- filename: kaizenautomation-com-agents-api-openapi.yml
  format: yaml
  label: Kaizen Agents API
  slug: kaizenautomation-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-agents-api-openapi.yml
- filename: kaizenautomation-com-authentication-api-openapi.yml
  format: yaml
  label: Kaizen Authentication API
  slug: kaizenautomation-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-authentication-api-openapi.yml
- filename: kaizenautomation-com-browser-sessions-api-openapi.yml
  format: yaml
  label: Kaizen Browser Sessions API
  slug: kaizenautomation-com-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-browser-sessions-api-openapi.yml
- filename: kaizenautomation-com-executions-api-openapi.yml
  format: yaml
  label: Kaizen Executions API
  slug: kaizenautomation-com-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-executions-api-openapi.yml
- filename: kaizenautomation-com-files-api-openapi.yml
  format: yaml
  label: Kaizen Files API
  slug: kaizenautomation-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-files-api-openapi.yml
- filename: kaizenautomation-com-instructor-api-openapi.yml
  format: yaml
  label: Kaizen Instructor API
  slug: kaizenautomation-com-instructor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-instructor-api-openapi.yml
- filename: kaizenautomation-com-logins-api-openapi.yml
  format: yaml
  label: Kaizen Logins API
  slug: kaizenautomation-com-logins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-logins-api-openapi.yml
- filename: kaizenautomation-com-webhooks-api-openapi.yml
  format: yaml
  label: Kaizen Webhooks API
  slug: kaizenautomation-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-webhooks-api-openapi.yml
- filename: kaizenautomation-com-workflows-api-openapi.yml
  format: yaml
  label: Kaizen Workflows API
  slug: kaizenautomation-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaizenautomation-com/openapi/kaizenautomation-com-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kaizenautomation.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - notion
  - openai
hosts:
- cert_expires: Feb  1 23:56:47 2027 GMT
  host: kaizenautomation.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kaizen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaizen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kaizen
provider_slug: kaizenautomation-com
slug: kaizenautomation-com-domain-security
source_filename: kaizenautomation-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaizenautomation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:56:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kaizenautomation.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaizenautomation-com/security/kaizenautomation-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare Automation
- Eligibility Verification
- Claim Research
- Credentialing
- Patient Intake
---
