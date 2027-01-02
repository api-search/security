---
api_specs:
- filename: omnara-com-auth-api-openapi.yml
  format: yaml
  label: Omnara Auth API
  slug: omnara-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnara-com/openapi/omnara-com-auth-api-openapi.yml
- filename: omnara-com-machines-api-openapi.yml
  format: yaml
  label: Omnara Machines API
  slug: omnara-com-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnara-com/openapi/omnara-com-machines-api-openapi.yml
- filename: omnara-com-relay-api-openapi.yml
  format: yaml
  label: Omnara Relay API
  slug: omnara-com-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnara-com/openapi/omnara-com-relay-api-openapi.yml
- filename: omnara-com-user-sessions-api-openapi.yml
  format: yaml
  label: Omnara User Sessions API
  slug: omnara-com-user-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnara-com/openapi/omnara-com-user-sessions-api-openapi.yml
- filename: omnara-com-user-settings-api-openapi.yml
  format: yaml
  label: Omnara User Settings API
  slug: omnara-com-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnara-com/openapi/omnara-com-user-settings-api-openapi.yml
- filename: omnara-com-workspaces-api-openapi.yml
  format: yaml
  label: Omnara Workspaces API
  slug: omnara-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnara-com/openapi/omnara-com-workspaces-api-openapi.yml
- filename: omnara-com-worktrees-api-openapi.yml
  format: yaml
  label: Omnara Worktrees API
  slug: omnara-com-worktrees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnara-com/openapi/omnara-com-worktrees-api-openapi.yml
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
  domain: omnara.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 18:11:50 2027 GMT
  host: omnara.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 03:31:09 2027 GMT
  host: docs.omnara.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 21:41:35 2027 GMT
  host: api.omnara.com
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
name: Omnara Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Omnara, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Omnara
provider_slug: omnara-com
slug: omnara-com-domain-security
source_filename: omnara-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: omnara.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 18:11:50 2027 GMT\n  hsts: false\n- host: docs.omnara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:31:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.omnara.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:41:35 2027 GMT\n  hsts: null\ndomains:\n- domain: omnara.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/omnara-com/security/omnara-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Open Source
- Platform
- Automation
---
