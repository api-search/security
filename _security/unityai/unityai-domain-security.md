---
api_specs:
- filename: unityai-call-centers-api-openapi.yml
  format: yaml
  label: UnityAI Call Centers API
  slug: unityai-call-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-call-centers-api-openapi.yml
- filename: unityai-calls-api-openapi.yml
  format: yaml
  label: UnityAI Calls API
  slug: unityai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-calls-api-openapi.yml
- filename: unityai-campaigns-api-openapi.yml
  format: yaml
  label: UnityAI Campaigns API
  slug: unityai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-campaigns-api-openapi.yml
- filename: unityai-credentials-api-openapi.yml
  format: yaml
  label: UnityAI Credentials API
  slug: unityai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-credentials-api-openapi.yml
- filename: unityai-jobs-api-openapi.yml
  format: yaml
  label: UnityAI Jobs API
  slug: unityai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-jobs-api-openapi.yml
- filename: unityai-locations-api-openapi.yml
  format: yaml
  label: UnityAI Locations API
  slug: unityai-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-locations-api-openapi.yml
- filename: unityai-organizations-api-openapi.yml
  format: yaml
  label: UnityAI Organizations API
  slug: unityai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-organizations-api-openapi.yml
- filename: unityai-phone-numbers-api-openapi.yml
  format: yaml
  label: UnityAI Phone Numbers API
  slug: unityai-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-phone-numbers-api-openapi.yml
- filename: unityai-practitioners-api-openapi.yml
  format: yaml
  label: UnityAI Practitioners API
  slug: unityai-practitioners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-practitioners-api-openapi.yml
- filename: unityai-strategies-api-openapi.yml
  format: yaml
  label: UnityAI Strategies API
  slug: unityai-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-strategies-api-openapi.yml
- filename: unityai-tasks-api-openapi.yml
  format: yaml
  label: UnityAI Tasks API
  slug: unityai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unityai.co
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar  7 05:15:51 2027 GMT
  host: www.unityai.co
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
name: UnityAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UnityAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UnityAI
provider_slug: unityai
slug: unityai-domain-security
source_filename: unityai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unityai.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 05:15:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: unityai.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unityai/security/unityai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Artificial Intelligence
- Hospital Operations
- Patient Flow
- Patient Logistics
- Workflow Automation
---
