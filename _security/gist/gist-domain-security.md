---
api_specs:
- filename: gist-chat-api-openapi.yml
  format: yaml
  label: Gist Chat API
  slug: gist-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-chat-api-openapi.yml
- filename: gist-health-api-openapi.yml
  format: yaml
  label: Gist Health API
  slug: gist-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-health-api-openapi.yml
- filename: gist-publishers-api-openapi.yml
  format: yaml
  label: Gist Publishers API
  slug: gist-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-publishers-api-openapi.yml
- filename: gist-questions-api-openapi.yml
  format: yaml
  label: Gist Questions API
  slug: gist-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-questions-api-openapi.yml
- filename: gist-root-api-openapi.yml
  format: yaml
  label: Gist Root API
  slug: gist-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-root-api-openapi.yml
- filename: gist-summaries-api-openapi.yml
  format: yaml
  label: Gist Summaries API
  slug: gist-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-summaries-api-openapi.yml
- filename: gist-threads-api-openapi.yml
  format: yaml
  label: Gist Threads API
  slug: gist-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gist/openapi/gist-threads-api-openapi.yml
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
  domain: gist.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prorata.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 05:39:06 2027 GMT
  host: gist.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 20:18:28 2027 GMT
  host: platform.gist.ai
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
- cert_expires: Jan 20 21:17:16 2027 GMT
  host: tp-at.prorata.ai
  hsts: null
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
name: Gist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gist, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gist
provider_slug: gist
slug: gist-domain-security
source_filename: gist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gist.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:39:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.gist.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:18:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: tp-at.prorata.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 21:17:16 2027 GMT\n  hsts: null\ndomains:\n- domain: gist.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: prorata.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gist/security/gist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- Advertising
- Marketing
- Brand Visibility
- Publishers
- Search
- Content
- Answer Engine
- Attribution
- Content Licensing
- Media
- RAG
- AdTech
---
