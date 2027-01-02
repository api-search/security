---
api_specs:
- filename: prorataai-chat-api-openapi.yml
  format: yaml
  label: ProRata.ai Chat API
  slug: prorataai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-chat-api-openapi.yml
- filename: prorataai-health-api-openapi.yml
  format: yaml
  label: ProRata.ai Health API
  slug: prorataai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-health-api-openapi.yml
- filename: prorataai-publishers-api-openapi.yml
  format: yaml
  label: ProRata.ai Publishers API
  slug: prorataai-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-publishers-api-openapi.yml
- filename: prorataai-questions-api-openapi.yml
  format: yaml
  label: ProRata.ai Questions API
  slug: prorataai-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-questions-api-openapi.yml
- filename: prorataai-root-api-openapi.yml
  format: yaml
  label: ProRata.ai Root API
  slug: prorataai-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-root-api-openapi.yml
- filename: prorataai-summaries-api-openapi.yml
  format: yaml
  label: ProRata.ai Summaries API
  slug: prorataai-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-summaries-api-openapi.yml
- filename: prorataai-threads-api-openapi.yml
  format: yaml
  label: ProRata.ai Threads API
  slug: prorataai-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prorataai/openapi/prorataai-threads-api-openapi.yml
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
hosts:
- cert_expires: Jan 20 21:17:16 2027 GMT
  host: prorata.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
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
- cert_expires: Mar 10 08:46:33 2027 GMT
  host: api.gist.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ProRata.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProRata.ai, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ProRata.ai
provider_slug: prorataai
slug: prorataai-domain-security
source_filename: prorataai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prorata.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 21:17:16 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: platform.gist.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:18:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gist.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 08:46:33 2027 GMT\n  hsts: null\ndomains:\n- domain: prorata.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gist.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prorataai/security/prorataai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Search
- Content
- Publishing
- Advertising
- Attribution
- Answer Engines
- Generative AI
- Media
- Content Licensing
---
