---
api_specs:
- filename: targon-completions-api-openapi.yml
  format: yaml
  label: Targon Completions API
  slug: targon-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targon/openapi/targon-completions-api-openapi.yml
- filename: targon-images-api-openapi.yml
  format: yaml
  label: Targon Images API
  slug: targon-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targon/openapi/targon-images-api-openapi.yml
- filename: targon-models-api-openapi.yml
  format: yaml
  label: Targon Models API
  slug: targon-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targon/openapi/targon-models-api-openapi.yml
- filename: targon-search-api-openapi.yml
  format: yaml
  label: Targon Search API
  slug: targon-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targon/openapi/targon-search-api-openapi.yml
- filename: targon-chat-completions-api-openapi.yml
  format: yaml
  label: Targon Chat Completions API
  slug: targon-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/targon/openapi/targon-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: targon.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 20:56:27 2027 GMT
  host: targon.com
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
- cert_expires: Feb 14 23:48:40 2027 GMT
  host: docs.targon.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 18:12:57 2027 GMT
  host: api.targon.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Targon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Targon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Targon
provider_slug: targon
slug: targon-domain-security
source_filename: targon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: targon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 20:56:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.targon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:48:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.targon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:12:57 2027 GMT\n  hsts: null\ndomains:\n- domain: targon.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  -\
  \ 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/targon/security/targon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- Decentralized
- Bittensor
---
