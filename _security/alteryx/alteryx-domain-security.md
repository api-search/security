---
api_specs:
- filename: alteryx-collections-api-openapi.yml
  format: yaml
  label: Alteryx Collections API
  slug: alteryx-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alteryx/openapi/alteryx-collections-api-openapi.yml
- filename: alteryx-credentials-api-openapi.yml
  format: yaml
  label: Alteryx Credentials API
  slug: alteryx-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alteryx/openapi/alteryx-credentials-api-openapi.yml
- filename: alteryx-jobs-api-openapi.yml
  format: yaml
  label: Alteryx Jobs API
  slug: alteryx-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alteryx/openapi/alteryx-jobs-api-openapi.yml
- filename: alteryx-schedules-api-openapi.yml
  format: yaml
  label: Alteryx Schedules API
  slug: alteryx-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alteryx/openapi/alteryx-schedules-api-openapi.yml
- filename: alteryx-users-api-openapi.yml
  format: yaml
  label: Alteryx Users API
  slug: alteryx-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alteryx/openapi/alteryx-users-api-openapi.yml
- filename: alteryx-workflows-api-openapi.yml
  format: yaml
  label: Alteryx Workflows API
  slug: alteryx-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alteryx/openapi/alteryx-workflows-api-openapi.yml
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
  domain: alteryx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Dec 27 12:10:21 2026 GMT
  host: www.alteryx.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 11:32:54 2027 GMT
  host: help.alteryx.com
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
- cert_expires: Jun 23 17:04:54 2027 GMT
  host: gallery.alteryx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Alteryx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alteryx, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Alteryx
provider_slug: alteryx
slug: alteryx-domain-security
source_filename: alteryx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alteryx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 12:10:21 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.alteryx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:32:54 2027 GMT\n  hsts: false\n- host: gallery.alteryx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 23 17:04:54 2027 GMT\n  hsts: null\ndomains:\n- domain: alteryx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alteryx/security/alteryx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Automation
- Data Engineering
- Data Preparation
- Data Science
- ETL
- Machine Learning
- Predictive Analytics
---
