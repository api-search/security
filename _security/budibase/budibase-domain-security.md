---
api_specs:
- filename: budibase-applications-api-openapi.yml
  format: yaml
  label: Budibase Applications API
  slug: budibase-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budibase/openapi/budibase-applications-api-openapi.yml
- filename: budibase-queries-api-openapi.yml
  format: yaml
  label: Budibase Queries API
  slug: budibase-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budibase/openapi/budibase-queries-api-openapi.yml
- filename: budibase-rows-api-openapi.yml
  format: yaml
  label: Budibase Rows API
  slug: budibase-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budibase/openapi/budibase-rows-api-openapi.yml
- filename: budibase-tables-api-openapi.yml
  format: yaml
  label: Budibase Tables API
  slug: budibase-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budibase/openapi/budibase-tables-api-openapi.yml
- filename: budibase-users-api-openapi.yml
  format: yaml
  label: Budibase Users API
  slug: budibase-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budibase/openapi/budibase-users-api-openapi.yml
- filename: budibase-metrics-api-openapi.yml
  format: yaml
  label: Budibase Metrics API
  slug: budibase-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budibase/openapi/budibase-metrics-api-openapi.yml
- filename: budibase-roles-api-openapi.yml
  format: yaml
  label: Budibase Roles API
  slug: budibase-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budibase/openapi/budibase-roles-api-openapi.yml
- filename: budibase-views-api-openapi.yml
  format: yaml
  label: Budibase Views API
  slug: budibase-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budibase/openapi/budibase-views-api-openapi.yml
- filename: budibase-workspaces-api-openapi.yml
  format: yaml
  label: Budibase Workspaces API
  slug: budibase-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/budibase/openapi/budibase-workspaces-api-openapi.yml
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
  domain: budibase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: budibase.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 11:04:15 2027 GMT
  host: budibase.com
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
- cert_expires: Jan 30 01:55:05 2027 GMT
  host: docs.budibase.com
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
- cert_expires: Jun 18 14:41:56 2027 GMT
  host: budibase.app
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
name: Budibase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Budibase, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Budibase
provider_slug: budibase
slug: budibase-domain-security
source_filename: budibase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: budibase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 11:04:15 2027 GMT\n  hsts: false\n- host: docs.budibase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:55:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: budibase.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 14:41:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: budibase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: budibase.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/budibase/security/budibase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Automation
- Internal Tools
- Low-Code
- Open Source
- Workflow Automation
---
