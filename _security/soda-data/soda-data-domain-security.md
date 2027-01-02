---
api_specs:
- filename: soda-data-attributes-api-openapi.yml
  format: yaml
  label: Soda Attributes API
  slug: soda-data-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-attributes-api-openapi.yml
- filename: soda-data-checks-api-openapi.yml
  format: yaml
  label: Soda Checks API
  slug: soda-data-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-checks-api-openapi.yml
- filename: soda-data-contracts-api-openapi.yml
  format: yaml
  label: Soda Contracts API
  slug: soda-data-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-contracts-api-openapi.yml
- filename: soda-data-data-standards-api-openapi.yml
  format: yaml
  label: Soda Data Standards API
  slug: soda-data-data-standards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-data-standards-api-openapi.yml
- filename: soda-data-datasets-api-openapi.yml
  format: yaml
  label: Soda Datasets API
  slug: soda-data-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-datasets-api-openapi.yml
- filename: soda-data-discovered-datasets-api-openapi.yml
  format: yaml
  label: Soda Discovered Datasets API
  slug: soda-data-discovered-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-discovered-datasets-api-openapi.yml
- filename: soda-data-incidents-api-openapi.yml
  format: yaml
  label: Soda Incidents API
  slug: soda-data-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-incidents-api-openapi.yml
- filename: soda-data-licensing-api-openapi.yml
  format: yaml
  label: Soda Licensing API
  slug: soda-data-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-licensing-api-openapi.yml
- filename: soda-data-notification-rules-api-openapi.yml
  format: yaml
  label: Soda Notification Rules API
  slug: soda-data-notification-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-notification-rules-api-openapi.yml
- filename: soda-data-runners-api-openapi.yml
  format: yaml
  label: Soda Runners API
  slug: soda-data-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-runners-api-openapi.yml
- filename: soda-data-scans-api-openapi.yml
  format: yaml
  label: Soda Scans API
  slug: soda-data-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-scans-api-openapi.yml
- filename: soda-data-secrets-api-openapi.yml
  format: yaml
  label: Soda Secrets API
  slug: soda-data-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-secrets-api-openapi.yml
- filename: soda-data-users-api-openapi.yml
  format: yaml
  label: Soda Users API
  slug: soda-data-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-users-api-openapi.yml
- filename: soda-data-utility-api-openapi.yml
  format: yaml
  label: Soda Utility API
  slug: soda-data-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-utility-api-openapi.yml
- filename: soda-data-data-sources-api-openapi.yml
  format: yaml
  label: Soda Data Sources API
  slug: soda-data-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-data-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: soda.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 16:13:24 2027 GMT
  host: www.soda.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 11:27:36 2027 GMT
  host: docs.soda.io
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
- cert_expires: Jun 29 00:27:52 2027 GMT
  host: cloud.soda.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Soda Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Soda, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Soda
provider_slug: soda-data
slug: soda-data-domain-security
source_filename: soda-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.soda.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:13:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.soda.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:27:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cloud.soda.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:27:52 2027 GMT\n  hsts: null\ndomains:\n- domain: soda.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soda-data/security/soda-data-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AIOps
- Data Quality
- Data Observability
- Data Contracts
- Data Governance
- Anomaly Detection
- Data Monitoring
- Data Testing
---
