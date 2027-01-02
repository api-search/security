---
api_specs:
- filename: vbout-account-api-openapi.yml
  format: yaml
  label: VBOUT Account API
  slug: vbout-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-account-api-openapi.yml
- filename: vbout-application-api-openapi.yml
  format: yaml
  label: VBOUT Application API
  slug: vbout-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-application-api-openapi.yml
- filename: vbout-automation-api-openapi.yml
  format: yaml
  label: VBOUT Automation API
  slug: vbout-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-automation-api-openapi.yml
- filename: vbout-contact-api-openapi.yml
  format: yaml
  label: VBOUT Contact API
  slug: vbout-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-contact-api-openapi.yml
- filename: vbout-email-marketing-api-openapi.yml
  format: yaml
  label: VBOUT Email Marketing API
  slug: vbout-email-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-email-marketing-api-openapi.yml
- filename: vbout-goals-api-openapi.yml
  format: yaml
  label: VBOUT Goals API
  slug: vbout-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-goals-api-openapi.yml
- filename: vbout-help-api-openapi.yml
  format: yaml
  label: VBOUT Help API
  slug: vbout-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-help-api-openapi.yml
- filename: vbout-pipeline-api-openapi.yml
  format: yaml
  label: VBOUT Pipeline API
  slug: vbout-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-pipeline-api-openapi.yml
- filename: vbout-popups-api-openapi.yml
  format: yaml
  label: VBOUT Popups API
  slug: vbout-popups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-popups-api-openapi.yml
- filename: vbout-settings-api-openapi.yml
  format: yaml
  label: VBOUT Settings API
  slug: vbout-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-settings-api-openapi.yml
- filename: vbout-social-media-api-openapi.yml
  format: yaml
  label: VBOUT Social Media API
  slug: vbout-social-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-social-media-api-openapi.yml
- filename: vbout-users-workflow-api-openapi.yml
  format: yaml
  label: VBOUT Users & Workflow API
  slug: vbout-users-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-users-workflow-api-openapi.yml
- filename: vbout-ai-chatbot-api-openapi.yml
  format: yaml
  label: VBOUT AI Chatbot API
  slug: vbout-ai-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vbout/openapi/vbout-ai-chatbot-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vbout.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Mar  7 06:52:47 2027 GMT
  host: vbout.com
  hsts: false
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
- cert_expires: Mar  7 06:52:47 2027 GMT
  host: developers.vbout.com
  hsts: false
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
- cert_expires: Mar  7 06:52:47 2027 GMT
  host: api.vbout.com
  hsts: false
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
name: VBOUT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VBOUT, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: VBOUT
provider_slug: vbout
slug: vbout-domain-security
source_filename: vbout-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vbout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:52:47 2027 GMT\n  hsts: false\n- host: developers.vbout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:52:47 2027 GMT\n  hsts: false\n- host: api.vbout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:52:47 2027 GMT\n  hsts: false\ndomains:\n- domain: vbout.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n\
  \  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vbout/security/vbout-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketing Automation
- Email Marketing
- Social Media
- Lead Management
- Landing Pages
- Chatbots
- Contacts
- Campaigns
- Software-as-a-Service
---
