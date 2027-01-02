---
api_specs:
- filename: nursa-clinicians-api-openapi.yml
  format: yaml
  label: Nursa Clinicians API
  slug: nursa-clinicians-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-clinicians-api-openapi.yml
- filename: nursa-downloads-api-openapi.yml
  format: yaml
  label: Nursa Downloads API
  slug: nursa-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-downloads-api-openapi.yml
- filename: nursa-facilities-api-openapi.yml
  format: yaml
  label: Nursa Facilities API
  slug: nursa-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-facilities-api-openapi.yml
- filename: nursa-facilities-webhooks-api-openapi.yml
  format: yaml
  label: Nursa Facilities webhooks API
  slug: nursa-facilities-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-facilities-webhooks-api-openapi.yml
- filename: nursa-licenses-api-openapi.yml
  format: yaml
  label: Nursa Licenses API
  slug: nursa-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-licenses-api-openapi.yml
- filename: nursa-marketplace-api-openapi.yml
  format: yaml
  label: Nursa Marketplace API
  slug: nursa-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-marketplace-api-openapi.yml
- filename: nursa-scheduled-shifts-api-openapi.yml
  format: yaml
  label: Nursa Scheduled shifts API
  slug: nursa-scheduled-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-scheduled-shifts-api-openapi.yml
- filename: nursa-shift-reports-api-openapi.yml
  format: yaml
  label: Nursa Shift reports API
  slug: nursa-shift-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-shift-reports-api-openapi.yml
- filename: nursa-shift-requests-api-openapi.yml
  format: yaml
  label: Nursa Shift requests API
  slug: nursa-shift-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-shift-requests-api-openapi.yml
- filename: nursa-shifts-api-openapi.yml
  format: yaml
  label: Nursa Shifts API
  slug: nursa-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-shifts-api-openapi.yml
- filename: nursa-support-api-openapi.yml
  format: yaml
  label: Nursa Support API
  slug: nursa-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-support-api-openapi.yml
- filename: nursa-user-webhooks-api-openapi.yml
  format: yaml
  label: Nursa User webhooks API
  slug: nursa-user-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-user-webhooks-api-openapi.yml
- filename: nursa-webhook-logs-api-openapi.yml
  format: yaml
  label: Nursa Webhook logs API
  slug: nursa-webhook-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nursa/openapi/nursa-webhook-logs-api-openapi.yml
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
  domain: nursa.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  4 06:20:47 2027 GMT
  host: nursa.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 05:23:30 2027 GMT
  host: developers.prod.nursa.com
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
- cert_expires: Feb 12 06:55:47 2027 GMT
  host: docs.nursa.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nursa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nursa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nursa
provider_slug: nursa
slug: nursa-domain-security
source_filename: nursa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nursa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 06:20:47 2027 GMT\n  hsts: false\n- host: developers.prod.nursa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:23:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nursa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:55:47 2027 GMT\n  hsts: false\ndomains:\n- domain: nursa.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nursa/security/nursa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Health
- Staffing
- Nursing
- Marketplace
- Workforce Management
- Scheduling
- Human Resources
- Per Diem
- Shifts
- Webhook
---
