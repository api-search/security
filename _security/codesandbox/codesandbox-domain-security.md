---
api_specs:
- filename: codesandbox-meta-api-openapi.yml
  format: yaml
  label: CodeSandbox Meta API
  slug: codesandbox-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesandbox/openapi/codesandbox-meta-api-openapi.yml
- filename: codesandbox-preview-host-api-openapi.yml
  format: yaml
  label: CodeSandbox Preview Host API
  slug: codesandbox-preview-host-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesandbox/openapi/codesandbox-preview-host-api-openapi.yml
- filename: codesandbox-preview-token-api-openapi.yml
  format: yaml
  label: CodeSandbox Preview Token API
  slug: codesandbox-preview-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesandbox/openapi/codesandbox-preview-token-api-openapi.yml
- filename: codesandbox-sandbox-api-openapi.yml
  format: yaml
  label: CodeSandbox Sandbox API
  slug: codesandbox-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesandbox/openapi/codesandbox-sandbox-api-openapi.yml
- filename: codesandbox-templates-api-openapi.yml
  format: yaml
  label: CodeSandbox Templates API
  slug: codesandbox-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesandbox/openapi/codesandbox-templates-api-openapi.yml
- filename: codesandbox-token-api-openapi.yml
  format: yaml
  label: CodeSandbox Token API
  slug: codesandbox-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesandbox/openapi/codesandbox-token-api-openapi.yml
- filename: codesandbox-vm-api-openapi.yml
  format: yaml
  label: CodeSandbox Vm API
  slug: codesandbox-vm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesandbox/openapi/codesandbox-vm-api-openapi.yml
- filename: codesandbox-workspace-api-openapi.yml
  format: yaml
  label: CodeSandbox Workspace API
  slug: codesandbox-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesandbox/openapi/codesandbox-workspace-api-openapi.yml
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
  domain: codesandbox.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 11:55:13 2027 GMT
  host: codesandbox.io
  hsts: false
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
- cert_expires: Feb  7 06:09:13 2027 GMT
  host: sandpack.codesandbox.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  7 06:09:13 2027 GMT
  host: api.codesandbox.io
  hsts: false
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
name: CodeSandbox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CodeSandbox, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CodeSandbox
provider_slug: codesandbox
slug: codesandbox-domain-security
source_filename: codesandbox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codesandbox.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 11:55:13 2027 GMT\n  hsts: false\n- host: sandpack.codesandbox.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:09:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.codesandbox.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:09:13 2027 GMT\n  hsts: false\ndomains:\n- domain: codesandbox.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codesandbox/security/codesandbox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Developer Tools
- Cloud IDE
- Code Sandboxes
- Browser Development
- AI Sandboxes
- Code Embedding
---
