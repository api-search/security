---
api_specs:
- filename: fareeqy-com-account-api-openapi.yml
  format: yaml
  label: Fareeqy Account API
  slug: fareeqy-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-account-api-openapi.yml
- filename: fareeqy-com-comments-api-openapi.yml
  format: yaml
  label: Fareeqy Comments API
  slug: fareeqy-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-comments-api-openapi.yml
- filename: fareeqy-com-discussions-api-openapi.yml
  format: yaml
  label: Fareeqy Discussions API
  slug: fareeqy-com-discussions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-discussions-api-openapi.yml
- filename: fareeqy-com-events-api-openapi.yml
  format: yaml
  label: Fareeqy Events API
  slug: fareeqy-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-events-api-openapi.yml
- filename: fareeqy-com-files-api-openapi.yml
  format: yaml
  label: Fareeqy Files API
  slug: fareeqy-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-files-api-openapi.yml
- filename: fareeqy-com-folders-api-openapi.yml
  format: yaml
  label: Fareeqy Folders API
  slug: fareeqy-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-folders-api-openapi.yml
- filename: fareeqy-com-members-api-openapi.yml
  format: yaml
  label: Fareeqy Members API
  slug: fareeqy-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-members-api-openapi.yml
- filename: fareeqy-com-projects-api-openapi.yml
  format: yaml
  label: Fareeqy Projects API
  slug: fareeqy-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-projects-api-openapi.yml
- filename: fareeqy-com-task-lists-api-openapi.yml
  format: yaml
  label: Fareeqy Task lists API
  slug: fareeqy-com-task-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-task-lists-api-openapi.yml
- filename: fareeqy-com-tasks-api-openapi.yml
  format: yaml
  label: Fareeqy Tasks API
  slug: fareeqy-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareeqy-com/openapi/fareeqy-com-tasks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fareeqy.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 08:49:46 2027 GMT
  host: fareeqy.com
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
- cert_expires: Feb 15 08:49:46 2027 GMT
  host: app.fareeqy.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fareeqy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fareeqy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fareeqy
provider_slug: fareeqy-com
slug: fareeqy-com-domain-security
source_filename: fareeqy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fareeqy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:49:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.fareeqy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:49:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fareeqy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fareeqy-com/security/fareeqy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Project Management
- Collaboration
- Arabic
- Software-as-a-Service
- Productivity
---
