---
api_specs:
- filename: entrypointai-collaborators-api-openapi.yml
  format: yaml
  label: Entry Point AI Collaborators API
  slug: entrypointai-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entrypointai/openapi/entrypointai-collaborators-api-openapi.yml
- filename: entrypointai-entry-point-ai-api-api-openapi.yml
  format: yaml
  label: Entry Point AI Entry Point AI API
  slug: entrypointai-entry-point-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entrypointai/openapi/entrypointai-entry-point-ai-api-api-openapi.yml
- filename: entrypointai-websites-api-openapi.yml
  format: yaml
  label: Entry Point AI Websites API
  slug: entrypointai-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entrypointai/openapi/entrypointai-websites-api-openapi.yml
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
  domain: entrypointai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: termly.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 28 12:23:48 2027 GMT
  host: www.entrypointai.com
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
- cert_expires: Jan 24 20:51:32 2027 GMT
  host: docs.entrypointai.com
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
- cert_expires: Feb 12 06:59:27 2027 GMT
  host: api.termly.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Entry Point AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Entry Point AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Entry Point AI
provider_slug: entrypointai
slug: entrypointai-domain-security
source_filename: entrypointai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.entrypointai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:23:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.entrypointai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:51:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.termly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:59:27 2027 GMT\n  hsts: null\ndomains:\n- domain: entrypointai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: termly.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/entrypointai/security/entrypointai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Platform
- Machine Learning
- Data Engineering
- Software-as-a-Service
---
