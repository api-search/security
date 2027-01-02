---
api_specs:
- filename: thriva-appointments-api-api-openapi.yml
  format: yaml
  label: Thriva Appointments API
  slug: thriva-appointments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-appointments-api-api-openapi.yml
- filename: thriva-auth-api-api-openapi.yml
  format: yaml
  label: Thriva Auth API
  slug: thriva-auth-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-auth-api-api-openapi.yml
- filename: thriva-biomarkers-api-api-openapi.yml
  format: yaml
  label: Thriva Biomarkers API
  slug: thriva-biomarkers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-biomarkers-api-api-openapi.yml
- filename: thriva-bulk-orders-api-api-openapi.yml
  format: yaml
  label: Thriva Bulk Orders API
  slug: thriva-bulk-orders-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-bulk-orders-api-api-openapi.yml
- filename: thriva-escalations-api-api-openapi.yml
  format: yaml
  label: Thriva Escalations API
  slug: thriva-escalations-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-escalations-api-api-openapi.yml
- filename: thriva-orders-api-api-openapi.yml
  format: yaml
  label: Thriva Orders API
  slug: thriva-orders-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-orders-api-api-openapi.yml
- filename: thriva-result-attachments-api-api-openapi.yml
  format: yaml
  label: Thriva Result attachments API
  slug: thriva-result-attachments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-result-attachments-api-api-openapi.yml
- filename: thriva-results-api-api-openapi.yml
  format: yaml
  label: Thriva Results API
  slug: thriva-results-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-results-api-api-openapi.yml
- filename: thriva-tracking-api-api-openapi.yml
  format: yaml
  label: Thriva Tracking API
  slug: thriva-tracking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-tracking-api-api-openapi.yml
- filename: thriva-users-api-api-openapi.yml
  format: yaml
  label: Thriva Users API
  slug: thriva-users-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thriva/openapi/thriva-users-api-api-openapi.yml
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
  domain: thriva.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thriva.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: thriva.co
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 16:07:56 2027 GMT
  host: docs.thriva.io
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
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: api.thriva.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Thriva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thriva, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Thriva
provider_slug: thriva
slug: thriva-domain-security
source_filename: thriva-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thriva.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.thriva.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:07:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.thriva.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: thriva.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: thriva.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thriva/security/thriva-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Diagnostics
- Blood Testing
- At-Home Testing
- Digital Health
- Lab Testing
- Webhook
- United Kingdom
---
