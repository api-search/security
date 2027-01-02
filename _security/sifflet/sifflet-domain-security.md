---
api_specs:
- filename: sifflet-assets-api-openapi.yml
  format: yaml
  label: Sifflet Assets API
  slug: sifflet-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-assets-api-openapi.yml
- filename: sifflet-calendars-api-openapi.yml
  format: yaml
  label: Sifflet Calendars API
  slug: sifflet-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-calendars-api-openapi.yml
- filename: sifflet-credentials-api-openapi.yml
  format: yaml
  label: Sifflet Credentials API
  slug: sifflet-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-credentials-api-openapi.yml
- filename: sifflet-dbt-integration-api-openapi.yml
  format: yaml
  label: Sifflet dbt integration API
  slug: sifflet-dbt-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-dbt-integration-api-openapi.yml
- filename: sifflet-declarative-assets-and-lineage-api-openapi.yml
  format: yaml
  label: Sifflet Declarative Assets and Lineage API
  slug: sifflet-declarative-assets-and-lineage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-declarative-assets-and-lineage-api-openapi.yml
- filename: sifflet-domains-api-openapi.yml
  format: yaml
  label: Sifflet Domains API
  slug: sifflet-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-domains-api-openapi.yml
- filename: sifflet-external-catalog-api-openapi.yml
  format: yaml
  label: Sifflet External Catalog API
  slug: sifflet-external-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-external-catalog-api-openapi.yml
- filename: sifflet-notification-rules-api-openapi.yml
  format: yaml
  label: Sifflet Notification Rules API
  slug: sifflet-notification-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-notification-rules-api-openapi.yml
- filename: sifflet-rule-api-openapi.yml
  format: yaml
  label: Sifflet Rule API
  slug: sifflet-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-rule-api-openapi.yml
- filename: sifflet-rule-run-api-openapi.yml
  format: yaml
  label: Sifflet Rule Run API
  slug: sifflet-rule-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-rule-run-api-openapi.yml
- filename: sifflet-sources-deprecated-api-openapi.yml
  format: yaml
  label: Sifflet Sources (deprecated) API
  slug: sifflet-sources-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-sources-deprecated-api-openapi.yml
- filename: sifflet-sources-v2-api-openapi.yml
  format: yaml
  label: Sifflet Sources (v2) API
  slug: sifflet-sources-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-sources-v2-api-openapi.yml
- filename: sifflet-teams-api-openapi.yml
  format: yaml
  label: Sifflet Teams API
  slug: sifflet-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-teams-api-openapi.yml
- filename: sifflet-users-api-openapi.yml
  format: yaml
  label: Sifflet Users API
  slug: sifflet-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-users-api-openapi.yml
- filename: sifflet-workspace-api-openapi.yml
  format: yaml
  label: Sifflet Workspace API
  slug: sifflet-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sifflet/openapi/sifflet-workspace-api-openapi.yml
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
  domain: siffletdata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 15:40:21 2027 GMT
  host: www.siffletdata.com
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
- cert_expires: Feb  9 08:30:11 2027 GMT
  host: docs.siffletdata.com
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
- cert_expires: Jun 26 00:47:15 2027 GMT
  host: demo.siffletdata.com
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
name: Sifflet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sifflet, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sifflet
provider_slug: sifflet
slug: sifflet-domain-security
source_filename: sifflet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.siffletdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:40:21 2027 GMT\n  hsts: false\n- host: docs.siffletdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:30:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: demo.siffletdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 00:47:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: siffletdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sifflet/security/sifflet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Analytics
- Data Observability
- Data Quality
- Data Catalog
- Data Lineage
- Data Governance
- Monitoring
- Metadata
- AI Agents
---
