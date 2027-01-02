---
api_specs:
- filename: botpress-admin-api-openapi.yml
  format: yaml
  label: Botpress Admin API
  slug: botpress-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botpress/openapi/botpress-admin-api-openapi.yml
- filename: botpress-conversations-api-openapi.yml
  format: yaml
  label: Botpress Conversations API
  slug: botpress-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botpress/openapi/botpress-conversations-api-openapi.yml
- filename: botpress-files-api-openapi.yml
  format: yaml
  label: Botpress Files API
  slug: botpress-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botpress/openapi/botpress-files-api-openapi.yml
- filename: botpress-messages-api-openapi.yml
  format: yaml
  label: Botpress Messages API
  slug: botpress-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botpress/openapi/botpress-messages-api-openapi.yml
- filename: botpress-tables-api-openapi.yml
  format: yaml
  label: Botpress Tables API
  slug: botpress-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botpress/openapi/botpress-tables-api-openapi.yml
- filename: botpress-users-api-openapi.yml
  format: yaml
  label: Botpress Users API
  slug: botpress-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botpress/openapi/botpress-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: botpress.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - hubspot
  - microsoft
  - slack
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: botpress.cloud
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 15:00:27 2027 GMT
  host: botpress.com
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
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: chat.botpress.cloud
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: api.botpress.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Botpress Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Botpress, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Botpress
provider_slug: botpress
slug: botpress-domain-security
source_filename: botpress-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: botpress.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:00:27 2027 GMT\n  hsts: false\n- host: chat.botpress.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.botpress.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: botpress.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: botpress.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/botpress/security/botpress-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Conversational AI
- Chat
- Open Source
- Bot Builder
- LLM
---
