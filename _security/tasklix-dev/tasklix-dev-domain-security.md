---
api_specs:
- filename: tasklix-dev-auth-api-openapi.yml
  format: yaml
  label: Tasklix Auth API
  slug: tasklix-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-auth-api-openapi.yml
- filename: tasklix-dev-fleet-api-openapi.yml
  format: yaml
  label: Tasklix Fleet API
  slug: tasklix-dev-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-fleet-api-openapi.yml
- filename: tasklix-dev-well-known-api-openapi.yml
  format: yaml
  label: Tasklix .well Known API
  slug: tasklix-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-well-known-api-openapi.yml
- filename: tasklix-dev-workspaces-api-openapi.yml
  format: yaml
  label: Tasklix Workspaces API
  slug: tasklix-dev-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tasklix.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 16:48:19 2027 GMT
  host: tasklix.dev
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jun  9 14:12:40 2027 GMT
  host: api.tasklix.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tasklix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tasklix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tasklix
provider_slug: tasklix-dev
slug: tasklix-dev-domain-security
source_filename: tasklix-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tasklix.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:48:19 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.tasklix.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 14:12:40 2027 GMT\n  hsts: null\ndomains:\n- domain: tasklix.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tasklix-dev/security/tasklix-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Automation
- Fleet Management
- Coordination
---
