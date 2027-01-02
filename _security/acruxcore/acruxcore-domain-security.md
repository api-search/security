---
api_specs:
- filename: acruxcore-account-api-openapi.yml
  format: yaml
  label: Acrux Core Account API
  slug: acruxcore-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acruxcore/openapi/acruxcore-account-api-openapi.yml
- filename: acruxcore-acrux-core-api-api-openapi.yml
  format: yaml
  label: Acrux Core Acrux Core API
  slug: acruxcore-acrux-core-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acruxcore/openapi/acruxcore-acrux-core-api-api-openapi.yml
- filename: acruxcore-prompts-api-openapi.yml
  format: yaml
  label: Acrux Core Prompts API
  slug: acruxcore-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acruxcore/openapi/acruxcore-prompts-api-openapi.yml
- filename: acruxcore-tools-api-openapi.yml
  format: yaml
  label: Acrux Core Tools API
  slug: acruxcore-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acruxcore/openapi/acruxcore-tools-api-openapi.yml
- filename: acruxcore-traces-api-openapi.yml
  format: yaml
  label: Acrux Core Traces API
  slug: acruxcore-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acruxcore/openapi/acruxcore-traces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: acruxcore.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  6 20:18:30 2027 GMT
  host: acruxcore.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  7 04:53:36 2027 GMT
  host: docs.acruxcore.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  6 20:18:30 2027 GMT
  host: api.acruxcore.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Acrux Core Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acrux Core, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Acrux Core
provider_slug: acruxcore
slug: acruxcore-domain-security
source_filename: acruxcore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acruxcore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 20:18:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.acruxcore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 04:53:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.acruxcore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 20:18:30 2027 GMT\n  hsts: null\ndomains:\n- domain: acruxcore.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acruxcore/security/acruxcore-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- LLMOps
- Open Source
- Platform
- Engineering
- Artificial Intelligence
---
