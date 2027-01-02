---
api_specs:
- filename: singlestore-files-api-openapi.yml
  format: yaml
  label: SingleStore Files API
  slug: singlestore-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlestore/openapi/singlestore-files-api-openapi.yml
- filename: singlestore-health-api-openapi.yml
  format: yaml
  label: SingleStore Health API
  slug: singlestore-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlestore/openapi/singlestore-health-api-openapi.yml
- filename: singlestore-jobs-api-openapi.yml
  format: yaml
  label: SingleStore Jobs API
  slug: singlestore-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlestore/openapi/singlestore-jobs-api-openapi.yml
- filename: singlestore-organizations-api-openapi.yml
  format: yaml
  label: SingleStore Organizations API
  slug: singlestore-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlestore/openapi/singlestore-organizations-api-openapi.yml
- filename: singlestore-queries-api-openapi.yml
  format: yaml
  label: SingleStore Queries API
  slug: singlestore-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlestore/openapi/singlestore-queries-api-openapi.yml
- filename: singlestore-regions-api-openapi.yml
  format: yaml
  label: SingleStore Regions API
  slug: singlestore-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlestore/openapi/singlestore-regions-api-openapi.yml
- filename: singlestore-secrets-api-openapi.yml
  format: yaml
  label: SingleStore Secrets API
  slug: singlestore-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlestore/openapi/singlestore-secrets-api-openapi.yml
- filename: singlestore-workspaces-api-openapi.yml
  format: yaml
  label: SingleStore Workspaces API
  slug: singlestore-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlestore/openapi/singlestore-workspaces-api-openapi.yml
- filename: singlestore-workspace-groups-api-openapi.yml
  format: yaml
  label: SingleStore Workspace Groups API
  slug: singlestore-workspace-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlestore/openapi/singlestore-workspace-groups-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: singlestore.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: www.singlestore.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 10:09:27 2027 GMT
  host: docs.singlestore.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 01:43:58 2027 GMT
  host: api.singlestore.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SingleStore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SingleStore, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SingleStore
provider_slug: singlestore
slug: singlestore-domain-security
source_filename: singlestore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.singlestore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.singlestore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 10:09:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.singlestore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 01:43:58 2027 GMT\n  hsts: null\ndomains:\n- domain: singlestore.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n \
  \ dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/singlestore/security/singlestore-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Database
- SQL
- Analytics
- Cloud
- Distributed SQL
---
