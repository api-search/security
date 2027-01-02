---
api_specs:
- filename: laserdata-account-api-openapi.yml
  format: yaml
  label: LaserData Account API
  slug: laserdata-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-account-api-openapi.yml
- filename: laserdata-api-keys-api-openapi.yml
  format: yaml
  label: LaserData API Keys API
  slug: laserdata-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-api-keys-api-openapi.yml
- filename: laserdata-audit-api-openapi.yml
  format: yaml
  label: LaserData Audit API
  slug: laserdata-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-audit-api-openapi.yml
- filename: laserdata-billing-api-openapi.yml
  format: yaml
  label: LaserData Billing API
  slug: laserdata-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-billing-api-openapi.yml
- filename: laserdata-cloud-accounts-api-openapi.yml
  format: yaml
  label: LaserData Cloud Accounts API
  slug: laserdata-cloud-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-cloud-accounts-api-openapi.yml
- filename: laserdata-clouds-api-openapi.yml
  format: yaml
  label: LaserData Clouds API
  slug: laserdata-clouds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-clouds-api-openapi.yml
- filename: laserdata-connectors-api-openapi.yml
  format: yaml
  label: LaserData Connectors API
  slug: laserdata-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-connectors-api-openapi.yml
- filename: laserdata-deployments-api-openapi.yml
  format: yaml
  label: LaserData Deployments API
  slug: laserdata-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-deployments-api-openapi.yml
- filename: laserdata-divisions-api-openapi.yml
  format: yaml
  label: LaserData Divisions API
  slug: laserdata-divisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-divisions-api-openapi.yml
- filename: laserdata-environments-api-openapi.yml
  format: yaml
  label: LaserData Environments API
  slug: laserdata-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-environments-api-openapi.yml
- filename: laserdata-invitations-api-openapi.yml
  format: yaml
  label: LaserData Invitations API
  slug: laserdata-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-invitations-api-openapi.yml
- filename: laserdata-members-api-openapi.yml
  format: yaml
  label: LaserData Members API
  slug: laserdata-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-members-api-openapi.yml
- filename: laserdata-notification-channels-api-openapi.yml
  format: yaml
  label: LaserData Notification Channels API
  slug: laserdata-notification-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-notification-channels-api-openapi.yml
- filename: laserdata-notification-subscriptions-api-openapi.yml
  format: yaml
  label: LaserData Notification Subscriptions API
  slug: laserdata-notification-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-notification-subscriptions-api-openapi.yml
- filename: laserdata-notifications-api-openapi.yml
  format: yaml
  label: LaserData Notifications API
  slug: laserdata-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-notifications-api-openapi.yml
- filename: laserdata-payments-api-openapi.yml
  format: yaml
  label: LaserData Payments API
  slug: laserdata-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-payments-api-openapi.yml
- filename: laserdata-roles-api-openapi.yml
  format: yaml
  label: LaserData Roles API
  slug: laserdata-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-roles-api-openapi.yml
- filename: laserdata-tenants-api-openapi.yml
  format: yaml
  label: LaserData Tenants API
  slug: laserdata-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserdata/openapi/laserdata-tenants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: laserdata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: laserdata.cloud
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 18:25:13 2027 GMT
  host: laserdata.com
  hsts: false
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
- cert_expires: Mar  3 23:09:13 2027 GMT
  host: docs.laserdata.cloud
  hsts: false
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
- cert_expires: Jan 19 05:13:36 2027 GMT
  host: api.laserdata.cloud
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LaserData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LaserData, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: LaserData
provider_slug: laserdata
slug: laserdata-domain-security
source_filename: laserdata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: laserdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:25:13 2027 GMT\n  hsts: false\n- host: docs.laserdata.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:09:13 2027 GMT\n  hsts: false\n- host: api.laserdata.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 05:13:36 2027 GMT\n  hsts: null\ndomains:\n- domain: laserdata.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n\
  \  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: laserdata.cloud\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/laserdata/security/laserdata-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Streaming
- Message Streaming
- Event Streaming
- Data Infrastructure
- Real-Time
- Apache Iggy
- Rust
- Cloud Infrastructure
- AI Agents
- Observability
- Company
---
