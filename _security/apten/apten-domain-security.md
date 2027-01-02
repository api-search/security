---
api_specs:
- filename: apten-calls-api-openapi.yml
  format: yaml
  label: Apten Calls API
  slug: apten-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-calls-api-openapi.yml
- filename: apten-dnc-api-openapi.yml
  format: yaml
  label: Apten Dnc API
  slug: apten-dnc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-dnc-api-openapi.yml
- filename: apten-events-api-openapi.yml
  format: yaml
  label: Apten Events API
  slug: apten-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-events-api-openapi.yml
- filename: apten-leads-api-openapi.yml
  format: yaml
  label: Apten Leads API
  slug: apten-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-leads-api-openapi.yml
- filename: apten-tags-api-openapi.yml
  format: yaml
  label: Apten Tags API
  slug: apten-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-tags-api-openapi.yml
- filename: apten-usage-api-openapi.yml
  format: yaml
  label: Apten Usage API
  slug: apten-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-usage-api-openapi.yml
- filename: apten-webchat-api-openapi.yml
  format: yaml
  label: Apten Webchat API
  slug: apten-webchat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apten/openapi/apten-webchat-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apten.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: attent.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar 10 07:33:06 2027 GMT
  host: www.apten.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 10:42:02 2027 GMT
  host: docs.apten.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: api.attent.app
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
name: Apten, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apten, Inc., probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Apten, Inc.
provider_slug: apten
slug: apten-domain-security
source_filename: apten-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apten.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 07:33:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.apten.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:42:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.attent.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: apten.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: attent.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apten/security/apten-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Lead Management
- Sales Automation
- SMS
- Voice
- Web Chat
- CRM Integration
- Student Admissions
- Webhook
- Company
---
