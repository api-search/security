---
api_specs:
- filename: textcortex-balance-api-openapi.yml
  format: yaml
  label: Textcortex Balance API
  slug: textcortex-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textcortex/openapi/textcortex-balance-api-openapi.yml
- filename: textcortex-chat-completions-api-openapi.yml
  format: yaml
  label: Textcortex Chat Completions API
  slug: textcortex-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textcortex/openapi/textcortex-chat-completions-api-openapi.yml
- filename: textcortex-models-api-openapi.yml
  format: yaml
  label: Textcortex Models API
  slug: textcortex-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textcortex/openapi/textcortex-models-api-openapi.yml
- filename: textcortex-responses-api-openapi.yml
  format: yaml
  label: Textcortex Responses API
  slug: textcortex-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textcortex/openapi/textcortex-responses-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: textcortex.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 11 12:53:09 2027 GMT
  host: www.textcortex.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 08:03:05 2027 GMT
  host: docs.textcortex.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 03:00:47 2027 GMT
  host: api.textcortex.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Textcortex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Textcortex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Textcortex
provider_slug: textcortex
slug: textcortex-domain-security
source_filename: textcortex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.textcortex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:53:09 2027 GMT\n  hsts: false\n- host: docs.textcortex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:03:05 2027 GMT\n  hsts: false\n- host: api.textcortex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:00:47 2027 GMT\n  hsts: false\ndomains:\n- domain: textcortex.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/textcortex/security/textcortex-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Text Generation
- LLM
- Chat Completions
- OpenAI-Compatible
- Content Generation
- Developer Tools
- Foundation Models
---
