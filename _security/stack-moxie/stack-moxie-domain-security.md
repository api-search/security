---
api_specs:
- filename: stack-moxie-how-to-administer-api-openapi.yml
  format: yaml
  label: 'Stack Moxie How To: Administer API'
  slug: stack-moxie-how-to-administer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-moxie/openapi/stack-moxie-how-to-administer-api-openapi.yml
- filename: stack-moxie-how-to-automate-api-openapi.yml
  format: yaml
  label: 'Stack Moxie How To: Automate API'
  slug: stack-moxie-how-to-automate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-moxie/openapi/stack-moxie-how-to-automate-api-openapi.yml
- filename: stack-moxie-how-to-integrate-api-openapi.yml
  format: yaml
  label: 'Stack Moxie How To: Integrate API'
  slug: stack-moxie-how-to-integrate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-moxie/openapi/stack-moxie-how-to-integrate-api-openapi.yml
- filename: stack-moxie-how-to-organize-api-openapi.yml
  format: yaml
  label: 'Stack Moxie How To: Organize API'
  slug: stack-moxie-how-to-organize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-moxie/openapi/stack-moxie-how-to-organize-api-openapi.yml
- filename: stack-moxie-how-to-test-api-openapi.yml
  format: yaml
  label: 'Stack Moxie How To: Test API'
  slug: stack-moxie-how-to-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-moxie/openapi/stack-moxie-how-to-test-api-openapi.yml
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
  domain: stackmoxie.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - hubspot
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb  5 07:24:17 2027 GMT
  host: stackmoxie.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 19 05:39:31 2027 GMT
  host: api.stackmoxie.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: app.stackmoxie.com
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
name: Stack Moxie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stack Moxie, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stack Moxie
provider_slug: stack-moxie
slug: stack-moxie-domain-security
source_filename: stack-moxie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stackmoxie.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:24:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.stackmoxie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 05:39:31 2027 GMT\n  hsts: false\n- host: app.stackmoxie.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stackmoxie.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stack-moxie/security/stack-moxie-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Revenue Operations
- Marketing Operations
- Observability
- Monitoring
- Testing
- Test Automation
- QA Automation
- Marketing Automation
- Email Deliverability
- Salesforce
- Marketo
- gRPC
- Software-as-a-Service
---
