---
api_specs:
- filename: delphi-audience-api-openapi.yml
  format: yaml
  label: Delphi Audience API
  slug: delphi-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-audience-api-openapi.yml
- filename: delphi-clone-api-openapi.yml
  format: yaml
  label: Delphi Clone API
  slug: delphi-clone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-clone-api-openapi.yml
- filename: delphi-conversations-api-openapi.yml
  format: yaml
  label: Delphi Conversations API
  slug: delphi-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-conversations-api-openapi.yml
- filename: delphi-questions-api-openapi.yml
  format: yaml
  label: Delphi Questions API
  slug: delphi-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-questions-api-openapi.yml
- filename: delphi-search-api-openapi.yml
  format: yaml
  label: Delphi Search API
  slug: delphi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-search-api-openapi.yml
- filename: delphi-tags-api-openapi.yml
  format: yaml
  label: Delphi Tags API
  slug: delphi-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-tags-api-openapi.yml
- filename: delphi-usage-api-openapi.yml
  format: yaml
  label: Delphi Usage API
  slug: delphi-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-usage-api-openapi.yml
- filename: delphi-voice-api-openapi.yml
  format: yaml
  label: Delphi Voice API
  slug: delphi-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delphi/openapi/delphi-voice-api-openapi.yml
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
  domain: delphi.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: delphi.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Feb 23 19:42:25 2027 GMT
  host: www.delphi.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 09:26:01 2027 GMT
  host: docs.delphi.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 25 10:46:17 2027 GMT
  host: api.delphi.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Delphi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delphi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Delphi
provider_slug: delphi
slug: delphi-domain-security
source_filename: delphi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.delphi.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:42:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.delphi.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:26:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.delphi.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:46:17 2027 GMT\n  hsts: null\ndomains:\n- domain: delphi.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: delphi.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delphi/security/delphi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Clones
- Digital Minds
- Conversational AI
- Voice
- Search
- RAG
- Knowledge Base
- Creator Economy
- Webhook
---
