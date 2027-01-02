---
api_specs:
- filename: writer-file-api-api-openapi.yml
  format: yaml
  label: Writer File API
  slug: writer-file-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-file-api-api-openapi.yml
- filename: writer-generation-api-api-openapi.yml
  format: yaml
  label: Writer Generation API
  slug: writer-generation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-generation-api-api-openapi.yml
- filename: writer-kg-api-api-openapi.yml
  format: yaml
  label: Writer KG API
  slug: writer-kg-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-kg-api-api-openapi.yml
- filename: writer-template-api-openapi.yml
  format: yaml
  label: Writer Template API
  slug: writer-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-template-api-openapi.yml
- filename: writer-tools-api-api-openapi.yml
  format: yaml
  label: Writer Tools API
  slug: writer-tools-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-tools-api-api-openapi.yml
- filename: writer-translation-api-openapi.yml
  format: yaml
  label: Writer Translation API
  slug: writer-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-translation-api-openapi.yml
- filename: writer-vision-api-openapi.yml
  format: yaml
  label: Writer Vision API
  slug: writer-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-vision-api-openapi.yml
- filename: writer-consumption-api-api-openapi.yml
  format: yaml
  label: Writer Consumption API
  slug: writer-consumption-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-consumption-api-api-openapi.yml
- filename: writer-logs-export-api-api-openapi.yml
  format: yaml
  label: Writer Logs Export API
  slug: writer-logs-export-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writer/openapi/writer-logs-export-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: writer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Mar  4 20:28:38 2027 GMT
  host: writer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 11:42:43 2027 GMT
  host: dev.writer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:24:17 2027 GMT
  host: api.writer.com
  hsts: true
  hsts_max_age: 31536000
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
name: Writer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Writer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Writer
provider_slug: writer
slug: writer-domain-security
source_filename: writer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: writer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 20:28:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.writer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:42:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.writer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:24:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: writer.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n\
  \  - notion\n  - slack\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/writer/security/writer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- LLM
- Enterprise
- Content Generation
- Palmyra
- Agents
- Foundation Models
---
