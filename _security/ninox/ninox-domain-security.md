---
api_specs:
- filename: ninox-fields-api-openapi.yml
  format: yaml
  label: Ninox Fields API
  slug: ninox-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-fields-api-openapi.yml
- filename: ninox-modules-api-openapi.yml
  format: yaml
  label: Ninox Modules API
  slug: ninox-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-modules-api-openapi.yml
- filename: ninox-records-api-openapi.yml
  format: yaml
  label: Ninox Records API
  slug: ninox-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-records-api-openapi.yml
- filename: ninox-tables-api-openapi.yml
  format: yaml
  label: Ninox Tables API
  slug: ninox-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-tables-api-openapi.yml
- filename: ninox-workspace-api-openapi.yml
  format: yaml
  label: Ninox Workspace API
  slug: ninox-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ninox.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - openai
hosts:
- cert_expires: Jun 27 04:33:06 2027 GMT
  host: ninox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 06:31:34 2027 GMT
  host: docs.ninox.com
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
- cert_expires: Mar  9 08:42:13 2027 GMT
  host: go.ninox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ninox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ninox, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ninox
provider_slug: ninox
slug: ninox-domain-security
source_filename: ninox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ninox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 04:33:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ninox.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:31:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: go.ninox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 08:42:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ninox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ninox/security/ninox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Low-Code
- Database
- No-Code
- Application Development
- Workflow Automation
- Business Apps
- Productivity
---
