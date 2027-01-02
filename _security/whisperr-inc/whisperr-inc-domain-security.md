---
api_specs:
- filename: whisperr-inc-dashboard-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Dashboard API
  slug: whisperr-inc-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-dashboard-api-openapi.yml
- filename: whisperr-inc-decisioning-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Decisioning API
  slug: whisperr-inc-decisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-decisioning-api-openapi.yml
- filename: whisperr-inc-delivery-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Delivery API
  slug: whisperr-inc-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-delivery-api-openapi.yml
- filename: whisperr-inc-ingestion-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Ingestion API
  slug: whisperr-inc-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-ingestion-api-openapi.yml
- filename: whisperr-inc-internal-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Internal API
  slug: whisperr-inc-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-internal-api-openapi.yml
- filename: whisperr-inc-system-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. System API
  slug: whisperr-inc-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-system-api-openapi.yml
- filename: whisperr-inc-users-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Users API
  slug: whisperr-inc-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whisperr.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  6 22:15:55 2027 GMT
  host: whisperr.net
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
- cert_expires: Jan 27 09:46:16 2027 GMT
  host: docs.whisperr.net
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
- cert_expires: Feb  7 03:01:56 2027 GMT
  host: api.whisperr.net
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
name: Whisperr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whisperr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Whisperr
provider_slug: whisperr-inc
slug: whisperr-inc-domain-security
source_filename: whisperr-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whisperr.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 22:15:55 2027 GMT\n  hsts: false\n- host: docs.whisperr.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 09:46:16 2027 GMT\n  hsts: false\n- host: api.whisperr.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 03:01:56 2027 GMT\n  hsts: null\ndomains:\n- domain: whisperr.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whisperr-inc/security/whisperr-inc-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Customer Retention
- Churn
- Marketing Automation
- Artificial Intelligence
- Software-as-a-Service
- Subscription
- Customer Engagement
- Event Ingestion
- Analytics
- Customer Data
- Email Delivery
- Agents
---
