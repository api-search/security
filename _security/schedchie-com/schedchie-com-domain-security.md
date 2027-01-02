---
api_specs:
- filename: schedchie-com-analytics-api-openapi.yml
  format: yaml
  label: Schedchie Analytics API
  slug: schedchie-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-analytics-api-openapi.yml
- filename: schedchie-com-approvals-api-openapi.yml
  format: yaml
  label: Schedchie Approvals API
  slug: schedchie-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-approvals-api-openapi.yml
- filename: schedchie-com-media-api-openapi.yml
  format: yaml
  label: Schedchie Media API
  slug: schedchie-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-media-api-openapi.yml
- filename: schedchie-com-members-api-openapi.yml
  format: yaml
  label: Schedchie Members API
  slug: schedchie-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-members-api-openapi.yml
- filename: schedchie-com-notes-api-openapi.yml
  format: yaml
  label: Schedchie Notes API
  slug: schedchie-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-notes-api-openapi.yml
- filename: schedchie-com-posts-api-openapi.yml
  format: yaml
  label: Schedchie Posts API
  slug: schedchie-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-posts-api-openapi.yml
- filename: schedchie-com-workspace-api-openapi.yml
  format: yaml
  label: Schedchie Workspace API
  slug: schedchie-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-workspace-api-openapi.yml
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
      target: www.schedchie.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: schedchie.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 24 19:56:44 2027 GMT
  host: schedchie.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 19:56:44 2027 GMT
  host: www.schedchie.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 19:56:44 2027 GMT
  host: api.schedchie.com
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
name: Schedchie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schedchie, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Schedchie
provider_slug: schedchie-com
slug: schedchie-com-domain-security
source_filename: schedchie-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schedchie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:56:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.schedchie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:56:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.schedchie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:56:44 2027 GMT\n  hsts: null\ndomains:\n- domain: schedchie.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n\
  \  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.schedchie.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/schedchie-com/security/schedchie-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Social Media
- Scheduling
- Software-as-a-Service
- Marketing
- Automation
---
