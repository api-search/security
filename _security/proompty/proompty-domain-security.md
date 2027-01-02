---
api_specs:
- filename: proompty-chat-api-openapi.yml
  format: yaml
  label: Proompty Chat API
  slug: proompty-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-chat-api-openapi.yml
- filename: proompty-documents-api-openapi.yml
  format: yaml
  label: Proompty Documents API
  slug: proompty-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-documents-api-openapi.yml
- filename: proompty-me-api-openapi.yml
  format: yaml
  label: Proompty Me API
  slug: proompty-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-me-api-openapi.yml
- filename: proompty-prompt-api-openapi.yml
  format: yaml
  label: Proompty Prompt API
  slug: proompty-prompt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-prompt-api-openapi.yml
- filename: proompty-prompts-api-openapi.yml
  format: yaml
  label: Proompty Prompts API
  slug: proompty-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-prompts-api-openapi.yml
- filename: proompty-topic-api-openapi.yml
  format: yaml
  label: Proompty Topic API
  slug: proompty-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-topic-api-openapi.yml
- filename: proompty-topics-api-openapi.yml
  format: yaml
  label: Proompty Topics API
  slug: proompty-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-topics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: proompty.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: proompty.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 24 00:46:13 2027 GMT
  host: app.proompty.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Proompty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proompty, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Proompty
provider_slug: proompty
slug: proompty-domain-security
source_filename: proompty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proompty.com\n  https_record:\n    present: false\n  https: false\n- host: app.proompty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 00:46:13 2027 GMT\n  hsts: null\ndomains:\n- domain: proompty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proompty/security/proompty-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Prompts
---
