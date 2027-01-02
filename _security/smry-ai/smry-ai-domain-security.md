---
api_specs:
- filename: smry-ai-account-api-openapi.yml
  format: yaml
  label: smry-ai Account API
  slug: smry-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-account-api-openapi.yml
- filename: smry-ai-articles-api-openapi.yml
  format: yaml
  label: smry-ai Articles API
  slug: smry-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-articles-api-openapi.yml
- filename: smry-ai-collections-api-openapi.yml
  format: yaml
  label: smry-ai Collections API
  slug: smry-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-collections-api-openapi.yml
- filename: smry-ai-consumers-api-openapi.yml
  format: yaml
  label: smry-ai Consumers API
  slug: smry-ai-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-consumers-api-openapi.yml
- filename: smry-ai-feeds-api-openapi.yml
  format: yaml
  label: smry-ai Feeds API
  slug: smry-ai-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-feeds-api-openapi.yml
- filename: smry-ai-library-api-openapi.yml
  format: yaml
  label: smry-ai Library API
  slug: smry-ai-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-library-api-openapi.yml
- filename: smry-ai-monitors-api-openapi.yml
  format: yaml
  label: smry-ai Monitors API
  slug: smry-ai-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-monitors-api-openapi.yml
- filename: smry-ai-public-reading-api-openapi.yml
  format: yaml
  label: smry-ai Public reading API
  slug: smry-ai-public-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-public-reading-api-openapi.yml
- filename: smry-ai-scouting-api-openapi.yml
  format: yaml
  label: smry-ai Scouting API
  slug: smry-ai-scouting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-scouting-api-openapi.yml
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
  domain: smry.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 17:36:34 2027 GMT
  host: smry.ai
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
- cert_expires: Jan 25 15:10:25 2027 GMT
  host: api.smry.ai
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
- cert_expires: Feb 21 17:36:34 2027 GMT
  host: r.smry.ai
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
name: smry-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for smry-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: smry-ai
provider_slug: smry-ai
slug: smry-ai-domain-security
source_filename: smry-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smry.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:36:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.smry.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:10:25 2027 GMT\n  hsts: false\n- host: r.smry.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:36:34 2027 GMT\n  hsts: null\ndomains:\n- domain: smry.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smry-ai/security/smry-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- News
- RSS
- Summarization
- Productivity
---
