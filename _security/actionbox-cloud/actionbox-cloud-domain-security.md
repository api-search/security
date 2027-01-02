---
api_specs:
- filename: actionbox-cloud-account-api-openapi.yml
  format: yaml
  label: actionbox-cloud Account API
  slug: actionbox-cloud-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-account-api-openapi.yml
- filename: actionbox-cloud-actions-api-openapi.yml
  format: yaml
  label: actionbox-cloud Actions API
  slug: actionbox-cloud-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-actions-api-openapi.yml
- filename: actionbox-cloud-analytics-api-openapi.yml
  format: yaml
  label: actionbox-cloud Analytics API
  slug: actionbox-cloud-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-analytics-api-openapi.yml
- filename: actionbox-cloud-auth-api-openapi.yml
  format: yaml
  label: actionbox-cloud Auth API
  slug: actionbox-cloud-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-auth-api-openapi.yml
- filename: actionbox-cloud-billing-api-openapi.yml
  format: yaml
  label: actionbox-cloud Billing API
  slug: actionbox-cloud-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-billing-api-openapi.yml
- filename: actionbox-cloud-dashboard-api-openapi.yml
  format: yaml
  label: actionbox-cloud Dashboard API
  slug: actionbox-cloud-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-dashboard-api-openapi.yml
- filename: actionbox-cloud-devices-api-openapi.yml
  format: yaml
  label: actionbox-cloud Devices API
  slug: actionbox-cloud-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-devices-api-openapi.yml
- filename: actionbox-cloud-documentation-api-openapi.yml
  format: yaml
  label: actionbox-cloud Documentation API
  slug: actionbox-cloud-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-documentation-api-openapi.yml
- filename: actionbox-cloud-feedback-api-openapi.yml
  format: yaml
  label: actionbox-cloud Feedback API
  slug: actionbox-cloud-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-feedback-api-openapi.yml
- filename: actionbox-cloud-notifications-api-openapi.yml
  format: yaml
  label: actionbox-cloud Notifications API
  slug: actionbox-cloud-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-notifications-api-openapi.yml
- filename: actionbox-cloud-runs-api-openapi.yml
  format: yaml
  label: actionbox-cloud Runs API
  slug: actionbox-cloud-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-runs-api-openapi.yml
- filename: actionbox-cloud-slack-api-openapi.yml
  format: yaml
  label: actionbox-cloud Slack API
  slug: actionbox-cloud-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-slack-api-openapi.yml
- filename: actionbox-cloud-sources-api-openapi.yml
  format: yaml
  label: actionbox-cloud Sources API
  slug: actionbox-cloud-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-sources-api-openapi.yml
- filename: actionbox-cloud-system-api-openapi.yml
  format: yaml
  label: actionbox-cloud System API
  slug: actionbox-cloud-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-system-api-openapi.yml
- filename: actionbox-cloud-watches-api-openapi.yml
  format: yaml
  label: actionbox-cloud Watches API
  slug: actionbox-cloud-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-watches-api-openapi.yml
- filename: actionbox-cloud-webhooks-api-openapi.yml
  format: yaml
  label: actionbox-cloud Webhooks API
  slug: actionbox-cloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-webhooks-api-openapi.yml
- filename: actionbox-cloud-workspaces-api-openapi.yml
  format: yaml
  label: actionbox-cloud Workspaces API
  slug: actionbox-cloud-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbox-cloud/openapi/actionbox-cloud-workspaces-api-openapi.yml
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
  domain: actionbox.cloud
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 01:19:07 2027 GMT
  host: actionbox.cloud
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  8 01:19:07 2027 GMT
  host: api.actionbox.cloud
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: actionbox-cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for actionbox-cloud, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: actionbox-cloud
provider_slug: actionbox-cloud
slug: actionbox-cloud-domain-security
source_filename: actionbox-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: actionbox.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 01:19:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.actionbox.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 01:19:07 2027 GMT\n  hsts: null\ndomains:\n- domain: actionbox.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/actionbox-cloud/security/actionbox-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Human-in-the-loop
- Automation
- Approval
- Cloud
---
