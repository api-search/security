---
api_specs:
- filename: exec-collections-api-openapi.yml
  format: yaml
  label: Exec Collections API
  slug: exec-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exec/openapi/exec-collections-api-openapi.yml
- filename: exec-knowledge-hub-folders-api-openapi.yml
  format: yaml
  label: Exec Knowledge Hub - Folders API
  slug: exec-knowledge-hub-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exec/openapi/exec-knowledge-hub-folders-api-openapi.yml
- filename: exec-knowledge-hub-pages-api-openapi.yml
  format: yaml
  label: Exec Knowledge Hub - Pages API
  slug: exec-knowledge-hub-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exec/openapi/exec-knowledge-hub-pages-api-openapi.yml
- filename: exec-knowledge-hub-sources-api-openapi.yml
  format: yaml
  label: Exec Knowledge Hub - Sources API
  slug: exec-knowledge-hub-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exec/openapi/exec-knowledge-hub-sources-api-openapi.yml
- filename: exec-scenario-studio-api-openapi.yml
  format: yaml
  label: Exec Scenario Studio API
  slug: exec-scenario-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exec/openapi/exec-scenario-studio-api-openapi.yml
- filename: exec-scenarios-api-openapi.yml
  format: yaml
  label: Exec Scenarios API
  slug: exec-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exec/openapi/exec-scenarios-api-openapi.yml
- filename: exec-sessions-api-openapi.yml
  format: yaml
  label: Exec Sessions API
  slug: exec-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exec/openapi/exec-sessions-api-openapi.yml
- filename: exec-skills-api-openapi.yml
  format: yaml
  label: Exec Skills API
  slug: exec-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exec/openapi/exec-skills-api-openapi.yml
- filename: exec-workspace-api-openapi.yml
  format: yaml
  label: Exec Workspace API
  slug: exec-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exec/openapi/exec-workspace-api-openapi.yml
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
  domain: exec.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 24 23:20:55 2027 GMT
  host: www.exec.com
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
- cert_expires: Feb 24 23:20:55 2027 GMT
  host: docs.exec.com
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
- cert_expires: Feb 24 23:20:55 2027 GMT
  host: api.exec.com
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
name: Exec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exec, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Exec
provider_slug: exec
slug: exec-domain-security
source_filename: exec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.exec.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:20:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.exec.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:20:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.exec.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:20:55 2027 GMT\n  hsts: null\ndomains:\n- domain: exec.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exec/security/exec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Sales Enablement
- Training
- Roleplay
- Coaching
- Learning
- Knowledge Management
- LMS
---
