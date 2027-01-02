---
api_specs:
- filename: eon-accounts-api-openapi.yml
  format: yaml
  label: Eon Accounts API
  slug: eon-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-accounts-api-openapi.yml
- filename: eon-actionapprovals-api-openapi.yml
  format: yaml
  label: Eon Action Approvals API
  slug: eon-actionapprovals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-actionapprovals-api-openapi.yml
- filename: eon-auth-api-openapi.yml
  format: yaml
  label: Eon Auth API
  slug: eon-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-auth-api-openapi.yml
- filename: eon-backups-api-openapi.yml
  format: yaml
  label: Eon Backups API
  slug: eon-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-backups-api-openapi.yml
- filename: eon-billing-api-openapi.yml
  format: yaml
  label: Eon Billing API
  slug: eon-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-billing-api-openapi.yml
- filename: eon-dashboard-api-openapi.yml
  format: yaml
  label: Eon Dashboard API
  slug: eon-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-dashboard-api-openapi.yml
- filename: eon-iam-api-openapi.yml
  format: yaml
  label: Eon Iam API
  slug: eon-iam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-iam-api-openapi.yml
- filename: eon-jobs-api-openapi.yml
  format: yaml
  label: Eon Jobs API
  slug: eon-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-jobs-api-openapi.yml
- filename: eon-resources-api-openapi.yml
  format: yaml
  label: Eon Resources API
  slug: eon-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-resources-api-openapi.yml
- filename: eon-snapshots-api-openapi.yml
  format: yaml
  label: Eon Snapshots API
  slug: eon-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-snapshots-api-openapi.yml
- filename: eon-vaults-api-openapi.yml
  format: yaml
  label: Eon Vaults API
  slug: eon-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-vaults-api-openapi.yml
- filename: eon-backup-policies-api-openapi.yml
  format: yaml
  label: Eon Backup Policies API
  slug: eon-backup-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-backup-policies-api-openapi.yml
- filename: eon-database-snapshots-api-openapi.yml
  format: yaml
  label: Eon Database Snapshots API
  slug: eon-database-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eon/openapi/eon-database-snapshots-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:privacy@eon.io"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eon.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb  2 08:51:42 2027 GMT
  host: www.eon.io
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
- cert_expires: Feb  9 05:42:05 2027 GMT
  host: docs.eon.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jun 19 02:39:18 2027 GMT
  host: console.eon.io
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
name: Eon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Eon
provider_slug: eon
slug: eon-domain-security
source_filename: eon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eon.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 08:51:42 2027 GMT\n  hsts: false\n- host: docs.eon.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:42:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: console.eon.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 02:39:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: eon.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:privacy@eon.io\"\n  - 0 issue \"amazon.com\"\n  - 0\
  \ issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eon/security/eon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud Backup
- Data Protection
- Disaster Recovery
- Ransomware Protection
- Backup
- Cloud Storage
- Data Lake
- Multi-Cloud
- Amazon Web Services
- Microsoft Azure
- Google Cloud
---
