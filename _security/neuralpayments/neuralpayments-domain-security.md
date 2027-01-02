---
api_specs:
- filename: neuralpayments-account-api-openapi.yml
  format: yaml
  label: Neural Payments Account API
  slug: neuralpayments-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-account-api-openapi.yml
- filename: neuralpayments-card-api-openapi.yml
  format: yaml
  label: Neural Payments Card API
  slug: neuralpayments-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-card-api-openapi.yml
- filename: neuralpayments-fiuicustomization-api-openapi.yml
  format: yaml
  label: Neural Payments Fi UI Customization API
  slug: neuralpayments-fiuicustomization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-fiuicustomization-api-openapi.yml
- filename: neuralpayments-identifier-api-openapi.yml
  format: yaml
  label: Neural Payments Identifier API
  slug: neuralpayments-identifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-identifier-api-openapi.yml
- filename: neuralpayments-notification-api-openapi.yml
  format: yaml
  label: Neural Payments Notification API
  slug: neuralpayments-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-notification-api-openapi.yml
- filename: neuralpayments-request-for-pay-api-openapi.yml
  format: yaml
  label: Neural Payments Request for Pay API
  slug: neuralpayments-request-for-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-request-for-pay-api-openapi.yml
- filename: neuralpayments-scheduler-api-openapi.yml
  format: yaml
  label: Neural Payments Scheduler API
  slug: neuralpayments-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-scheduler-api-openapi.yml
- filename: neuralpayments-session-api-openapi.yml
  format: yaml
  label: Neural Payments Session API
  slug: neuralpayments-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-session-api-openapi.yml
- filename: neuralpayments-transfer-api-openapi.yml
  format: yaml
  label: Neural Payments Transfer API
  slug: neuralpayments-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-transfer-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: neuralpayments.com
  spf: true
hosts:
- cert_expires: Feb 11 18:05:25 2027 GMT
  host: www.neuralpayments.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 11 18:05:25 2027 GMT
  host: neuralpayments.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Neural Payments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neural Payments, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Neural Payments
provider_slug: neuralpayments
slug: neuralpayments-domain-security
source_filename: neuralpayments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neuralpayments.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:05:25 2027 GMT\n  hsts: false\n- host: neuralpayments.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:05:25 2027 GMT\n  hsts: false\ndomains:\n- domain: neuralpayments.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neuralpayments/security/neuralpayments-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Banking
- Fintech
- ACH
- RTP
---
