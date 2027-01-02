---
api_specs:
- filename: ezkielyna-store-images-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Images API
  slug: ezkielyna-store-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-images-api-openapi.yml
- filename: ezkielyna-store-messages-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Messages API
  slug: ezkielyna-store-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-messages-api-openapi.yml
- filename: ezkielyna-store-models-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Models API
  slug: ezkielyna-store-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-models-api-openapi.yml
- filename: ezkielyna-store-responses-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Responses API
  slug: ezkielyna-store-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-responses-api-openapi.yml
- filename: ezkielyna-store-chat-completions-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Chat Completions API
  slug: ezkielyna-store-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ezkielyna.store
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 10:31:44 2027 GMT
  host: ezkielyna.store
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ezkielyna Free Models Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ezkielyna Free Models, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ezkielyna Free Models
provider_slug: ezkielyna-store
slug: ezkielyna-store-domain-security
source_filename: ezkielyna-store-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ezkielyna.store\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:31:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ezkielyna.store\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ezkielyna-store/security/ezkielyna-store-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API credit
- AI models
- Digital products
- VPS
- QRIS payment
---
