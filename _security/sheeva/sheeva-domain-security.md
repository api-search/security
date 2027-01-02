---
api_specs:
- filename: sheeva-authentication-api-openapi.yml
  format: yaml
  label: Sheeva Authentication API
  slug: sheeva-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-authentication-api-openapi.yml
- filename: sheeva-credit-cards-api-openapi.yml
  format: yaml
  label: Sheeva Credit Cards API
  slug: sheeva-credit-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-credit-cards-api-openapi.yml
- filename: sheeva-driver-alerts-api-openapi.yml
  format: yaml
  label: Sheeva Driver Alerts API
  slug: sheeva-driver-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-driver-alerts-api-openapi.yml
- filename: sheeva-driver-api-openapi.yml
  format: yaml
  label: Sheeva Driver API
  slug: sheeva-driver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-driver-api-openapi.yml
- filename: sheeva-feedback-api-openapi.yml
  format: yaml
  label: Sheeva Feedback API
  slug: sheeva-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-feedback-api-openapi.yml
- filename: sheeva-loyalty-api-openapi.yml
  format: yaml
  label: Sheeva Loyalty API
  slug: sheeva-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-loyalty-api-openapi.yml
- filename: sheeva-parking-api-openapi.yml
  format: yaml
  label: Sheeva Parking API
  slug: sheeva-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-parking-api-openapi.yml
- filename: sheeva-payments-api-openapi.yml
  format: yaml
  label: Sheeva Payments API
  slug: sheeva-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-payments-api-openapi.yml
- filename: sheeva-service-hubs-points-of-interest-api-openapi.yml
  format: yaml
  label: Sheeva Service Hubs (Points Of Interest) API
  slug: sheeva-service-hubs-points-of-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-service-hubs-points-of-interest-api-openapi.yml
- filename: sheeva-session-api-openapi.yml
  format: yaml
  label: Sheeva Session API
  slug: sheeva-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-session-api-openapi.yml
- filename: sheeva-transactions-api-openapi.yml
  format: yaml
  label: Sheeva Transactions API
  slug: sheeva-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-transactions-api-openapi.yml
- filename: sheeva-upi-api-openapi.yml
  format: yaml
  label: Sheeva UPI API
  slug: sheeva-upi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-upi-api-openapi.yml
- filename: sheeva-vehicle-api-openapi.yml
  format: yaml
  label: Sheeva Vehicle API
  slug: sheeva-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-vehicle-api-openapi.yml
- filename: sheeva-vehicle-events-api-openapi.yml
  format: yaml
  label: Sheeva Vehicle Events API
  slug: sheeva-vehicle-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-vehicle-events-api-openapi.yml
- filename: sheeva-webhooks-api-openapi.yml
  format: yaml
  label: Sheeva Webhooks API
  slug: sheeva-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - cdn.webflow.com.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sheeva.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 27 19:01:51 2027 GMT
  host: sheeva.ai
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
- cert_expires: Feb 20 13:12:10 2027 GMT
  host: api-spec.sheeva.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: us-apis.sheeva.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sheeva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sheeva, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Sheeva
provider_slug: sheeva
slug: sheeva-domain-security
source_filename: sheeva-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sheeva.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:01:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-spec.sheeva.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 13:12:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: us-apis.sheeva.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sheeva.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - cdn.webflow.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sheeva/security/sheeva-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Connected Vehicles
- Automotive
- Payments
- Fintech
- In-Vehicle Payments
- EV Charging
- Parking
- Location Intelligence
- Mobility
---
