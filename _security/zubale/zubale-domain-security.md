---
api_specs:
- filename: zubale-api-documentation-for-external-notification-handler-api-openapi.yml
  format: yaml
  label: Zubale API Documentation for External Notification Handler API
  slug: zubale-api-documentation-for-external-notification-handler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zubale/openapi/zubale-api-documentation-for-external-notification-handler-api-openapi.yml
- filename: zubale-cancel-tasks-api-openapi.yml
  format: yaml
  label: Zubale Cancel tasks API
  slug: zubale-cancel-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zubale/openapi/zubale-cancel-tasks-api-openapi.yml
- filename: zubale-delivery-api-api-openapi.yml
  format: yaml
  label: Zubale Delivery API
  slug: zubale-delivery-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zubale/openapi/zubale-delivery-api-api-openapi.yml
- filename: zubale-external-outbound-api-openapi.yml
  format: yaml
  label: Zubale External outbound API
  slug: zubale-external-outbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zubale/openapi/zubale-external-outbound-api-openapi.yml
- filename: zubale-live-tracking-for-cencosud-api-openapi.yml
  format: yaml
  label: Zubale Live Tracking For Cencosud API
  slug: zubale-live-tracking-for-cencosud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zubale/openapi/zubale-live-tracking-for-cencosud-api-openapi.yml
- filename: zubale-picking-delivery-api-api-openapi.yml
  format: yaml
  label: Zubale Picking & Delivery API
  slug: zubale-picking-delivery-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zubale/openapi/zubale-picking-delivery-api-api-openapi.yml
- filename: zubale-product-catalog-api-openapi.yml
  format: yaml
  label: Zubale Product catalog API
  slug: zubale-product-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zubale/openapi/zubale-product-catalog-api-openapi.yml
- filename: zubale-webhook-payload-structure-for-order-notification-api-openapi.yml
  format: yaml
  label: 'Zubale Webhook: Payload Structure for Order Notification API'
  slug: zubale-webhook-payload-structure-for-order-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zubale/openapi/zubale-webhook-payload-structure-for-order-notification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: zubale.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- host: zubale.com
  https: false
  https_record:
    present: false
- cert_expires: May 28 23:59:59 2027 GMT
  host: api.zubale.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 23:59:59 2027 GMT
  host: api-cencosandbox.zubale.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zubale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zubale, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Zubale
provider_slug: zubale
slug: zubale-domain-security
source_filename: zubale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zubale.com\n  https_record:\n    present: false\n  https: false\n- host: api.zubale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: null\n- host: api-cencosandbox.zubale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zubale.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zubale/security/zubale-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Retail
- Latin America
- Software-as-a-Service
---
