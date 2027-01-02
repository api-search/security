---
api_specs:
- filename: muziekmakenmetai-nl-account-api-openapi.yml
  format: yaml
  label: Muziek maken met AI Account API
  slug: muziekmakenmetai-nl-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/muziekmakenmetai-nl/openapi/muziekmakenmetai-nl-account-api-openapi.yml
- filename: muziekmakenmetai-nl-capabilities-api-openapi.yml
  format: yaml
  label: Muziek maken met AI Capabilities API
  slug: muziekmakenmetai-nl-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/muziekmakenmetai-nl/openapi/muziekmakenmetai-nl-capabilities-api-openapi.yml
- filename: muziekmakenmetai-nl-music-api-openapi.yml
  format: yaml
  label: Muziek maken met AI Music API
  slug: muziekmakenmetai-nl-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/muziekmakenmetai-nl/openapi/muziekmakenmetai-nl-music-api-openapi.yml
- filename: muziekmakenmetai-nl-webhook-api-openapi.yml
  format: yaml
  label: Muziek maken met AI Webhook API
  slug: muziekmakenmetai-nl-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/muziekmakenmetai-nl/openapi/muziekmakenmetai-nl-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: muziekmakenmetai.nl
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 17:45:43 2027 GMT
  host: muziekmakenmetai.nl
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Muziek maken met AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Muziek maken met AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Muziek maken met AI
provider_slug: muziekmakenmetai-nl
slug: muziekmakenmetai-nl-domain-security
source_filename: muziekmakenmetai-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: muziekmakenmetai.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:45:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: muziekmakenmetai.nl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/muziekmakenmetai-nl/security/muziekmakenmetai-nl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Music
- Generation
- Netherlands
---
