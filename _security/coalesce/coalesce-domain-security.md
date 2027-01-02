---
api_specs:
- filename: coalesce-environments-api-openapi.yml
  format: yaml
  label: Coalesce Environments API
  slug: coalesce-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-environments-api-openapi.yml
- filename: coalesce-git-accounts-api-openapi.yml
  format: yaml
  label: Coalesce Git Accounts API
  slug: coalesce-git-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-git-accounts-api-openapi.yml
- filename: coalesce-nodes-api-openapi.yml
  format: yaml
  label: Coalesce Nodes API
  slug: coalesce-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-nodes-api-openapi.yml
- filename: coalesce-projects-api-openapi.yml
  format: yaml
  label: Coalesce Projects API
  slug: coalesce-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-projects-api-openapi.yml
- filename: coalesce-runs-api-openapi.yml
  format: yaml
  label: Coalesce Runs API
  slug: coalesce-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-runs-api-openapi.yml
- filename: coalesce-users-api-openapi.yml
  format: yaml
  label: Coalesce Users API
  slug: coalesce-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coalesce/openapi/coalesce-users-api-openapi.yml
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
  domain: coalesce.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coalescesoftware.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - postman
hosts:
- cert_expires: Mar  6 21:18:19 2027 GMT
  host: coalesce.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 02:13:54 2027 GMT
  host: docs.coalesce.io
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
- cert_expires: Mar 10 15:26:15 2027 GMT
  host: app.coalescesoftware.io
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
name: Coalesce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coalesce, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coalesce
provider_slug: coalesce
slug: coalesce-domain-security
source_filename: coalesce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coalesce.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:18:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.coalesce.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:13:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.coalescesoftware.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 15:26:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: coalesce.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n\
  \  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: coalescesoftware.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coalesce/security/coalesce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Transformation
- Snowflake
- Data Pipeline
- Data Catalog
- Data Quality
- Analytics
- Artificial Intelligence
---
