---
api_specs:
- filename: padlet-ai-recipe-boards-api-openapi.yml
  format: yaml
  label: Padlet AI Recipe Boards API
  slug: padlet-ai-recipe-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/padlet/openapi/padlet-ai-recipe-boards-api-openapi.yml
- filename: padlet-boards-api-openapi.yml
  format: yaml
  label: Padlet Boards API
  slug: padlet-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/padlet/openapi/padlet-boards-api-openapi.yml
- filename: padlet-comments-api-openapi.yml
  format: yaml
  label: Padlet Comments API
  slug: padlet-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/padlet/openapi/padlet-comments-api-openapi.yml
- filename: padlet-organizations-api-openapi.yml
  format: yaml
  label: Padlet Organizations API
  slug: padlet-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/padlet/openapi/padlet-organizations-api-openapi.yml
- filename: padlet-posts-api-openapi.yml
  format: yaml
  label: Padlet Posts API
  slug: padlet-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/padlet/openapi/padlet-posts-api-openapi.yml
- filename: padlet-reactions-api-openapi.yml
  format: yaml
  label: Padlet Reactions API
  slug: padlet-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/padlet/openapi/padlet-reactions-api-openapi.yml
- filename: padlet-users-api-openapi.yml
  format: yaml
  label: Padlet Users API
  slug: padlet-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/padlet/openapi/padlet-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: padlet.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: padlet.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
  - openai
  - twilio
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: padlet.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 15:01:30 2027 GMT
  host: padlet.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 19 00:02:41 2027 GMT
  host: docs.padlet.dev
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
- cert_expires: Feb  8 12:34:49 2027 GMT
  host: api.padlet.dev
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
name: Padlet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Padlet, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Padlet
provider_slug: padlet
slug: padlet-domain-security
source_filename: padlet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: padlet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:01:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.padlet.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 00:02:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.padlet.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:34:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: padlet.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: padlet.com\n      alpn:\n      - h2\n    agents: []\n- domain: padlet.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/padlet/security/padlet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Collaboration
- Education
- Visual Collaboration
- Content
- Boards
- Productivity
- JSON:API
- MCP
- EdTech
---
