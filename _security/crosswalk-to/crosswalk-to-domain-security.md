---
api_specs:
- filename: crosswalk-to-account-api-openapi.yml
  format: yaml
  label: crosswalk Account API
  slug: crosswalk-to-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-account-api-openapi.yml
- filename: crosswalk-to-crosswalks-api-openapi.yml
  format: yaml
  label: crosswalk Crosswalks API
  slug: crosswalk-to-crosswalks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-crosswalks-api-openapi.yml
- filename: crosswalk-to-files-api-openapi.yml
  format: yaml
  label: crosswalk Files API
  slug: crosswalk-to-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-files-api-openapi.yml
- filename: crosswalk-to-help-api-openapi.yml
  format: yaml
  label: crosswalk Help API
  slug: crosswalk-to-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-help-api-openapi.yml
- filename: crosswalk-to-mail-api-openapi.yml
  format: yaml
  label: crosswalk Mail API
  slug: crosswalk-to-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-mail-api-openapi.yml
- filename: crosswalk-to-open-api-openapi.yml
  format: yaml
  label: crosswalk Open API
  slug: crosswalk-to-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-open-api-openapi.yml
- filename: crosswalk-to-post-api-openapi.yml
  format: yaml
  label: crosswalk Post API
  slug: crosswalk-to-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-post-api-openapi.yml
- filename: crosswalk-to-read-api-openapi.yml
  format: yaml
  label: crosswalk Read API
  slug: crosswalk-to-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-read-api-openapi.yml
- filename: crosswalk-to-remove-api-openapi.yml
  format: yaml
  label: crosswalk Remove API
  slug: crosswalk-to-remove-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-remove-api-openapi.yml
- filename: crosswalk-to-tasks-api-openapi.yml
  format: yaml
  label: crosswalk Tasks API
  slug: crosswalk-to-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-tasks-api-openapi.yml
- filename: crosswalk-to-tune-api-openapi.yml
  format: yaml
  label: crosswalk Tune API
  slug: crosswalk-to-tune-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosswalk-to/openapi/crosswalk-to-tune-api-openapi.yml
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
  domain: crosswalk.to
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 02:15:14 2027 GMT
  host: crosswalk.to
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
- cert_expires: Feb 20 06:16:07 2027 GMT
  host: mcp.crosswalk.to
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: crosswalk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for crosswalk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: crosswalk
provider_slug: crosswalk-to
slug: crosswalk-to-domain-security
source_filename: crosswalk-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crosswalk.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 02:15:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.crosswalk.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:16:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crosswalk.to\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crosswalk-to/security/crosswalk-to-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Message boards
- Email
- Calendar
- File Sharing
---
