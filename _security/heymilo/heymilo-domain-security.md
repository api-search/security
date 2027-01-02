---
api_specs:
- filename: heymilo-ats-api-openapi.yml
  format: yaml
  label: HeyMilo ATS API
  slug: heymilo-ats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-ats-api-openapi.yml
- filename: heymilo-candidates-api-openapi.yml
  format: yaml
  label: HeyMilo Candidates API
  slug: heymilo-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-candidates-api-openapi.yml
- filename: heymilo-design-template-groups-api-openapi.yml
  format: yaml
  label: HeyMilo Design Template Groups API
  slug: heymilo-design-template-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-design-template-groups-api-openapi.yml
- filename: heymilo-design-templates-api-openapi.yml
  format: yaml
  label: HeyMilo Design Templates API
  slug: heymilo-design-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-design-templates-api-openapi.yml
- filename: heymilo-domains-api-openapi.yml
  format: yaml
  label: HeyMilo Domains API
  slug: heymilo-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-domains-api-openapi.yml
- filename: heymilo-email-template-groups-api-openapi.yml
  format: yaml
  label: HeyMilo Email Template Groups API
  slug: heymilo-email-template-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-email-template-groups-api-openapi.yml
- filename: heymilo-email-templates-api-openapi.yml
  format: yaml
  label: HeyMilo Email Templates API
  slug: heymilo-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-email-templates-api-openapi.yml
- filename: heymilo-health-api-openapi.yml
  format: yaml
  label: HeyMilo Health API
  slug: heymilo-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-health-api-openapi.yml
- filename: heymilo-interview-templates-api-openapi.yml
  format: yaml
  label: HeyMilo Interview Templates API
  slug: heymilo-interview-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-interview-templates-api-openapi.yml
- filename: heymilo-interviewers-api-openapi.yml
  format: yaml
  label: HeyMilo Interviewers API
  slug: heymilo-interviewers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-interviewers-api-openapi.yml
- filename: heymilo-interviews-api-openapi.yml
  format: yaml
  label: HeyMilo Interviews API
  slug: heymilo-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-interviews-api-openapi.yml
- filename: heymilo-phone-numbers-api-openapi.yml
  format: yaml
  label: HeyMilo Phone Numbers API
  slug: heymilo-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-phone-numbers-api-openapi.yml
- filename: heymilo-questions-api-openapi.yml
  format: yaml
  label: HeyMilo Questions API
  slug: heymilo-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-questions-api-openapi.yml
- filename: heymilo-schema-discovery-api-openapi.yml
  format: yaml
  label: HeyMilo Schema Discovery API
  slug: heymilo-schema-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-schema-discovery-api-openapi.yml
- filename: heymilo-sender-emails-api-openapi.yml
  format: yaml
  label: HeyMilo Sender Emails API
  slug: heymilo-sender-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-sender-emails-api-openapi.yml
- filename: heymilo-voices-api-openapi.yml
  format: yaml
  label: HeyMilo Voices API
  slug: heymilo-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-voices-api-openapi.yml
- filename: heymilo-webhooks-api-openapi.yml
  format: yaml
  label: HeyMilo Webhooks API
  slug: heymilo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-webhooks-api-openapi.yml
- filename: heymilo-workspaces-api-openapi.yml
  format: yaml
  label: HeyMilo Workspaces API
  slug: heymilo-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymilo/openapi/heymilo-workspaces-api-openapi.yml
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
  domain: heymilo.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 00:46:32 2027 GMT
  host: www.heymilo.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 15:11:35 2027 GMT
  host: docs.heymilo.ai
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
- cert_expires: Feb  1 12:52:38 2027 GMT
  host: api.heymilo.ai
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
name: HeyMilo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HeyMilo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HeyMilo
provider_slug: heymilo
slug: heymilo-domain-security
source_filename: heymilo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.heymilo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 00:46:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.heymilo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 15:11:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.heymilo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 12:52:38 2027 GMT\n  hsts: null\ndomains:\n- domain: heymilo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  -\
  \ google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heymilo/security/heymilo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Recruiting
- Hiring
- Human Resources
- Artificial Intelligence
- AI Agents
- Interviewing
- Candidate Screening
- Voice AI
- Webhook
- ATS Integration
---
