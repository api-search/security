---
api_specs:
- filename: push-account-api-openapi.yml
  format: yaml
  label: Push Account API
  slug: push-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-account-api-openapi.yml
- filename: push-audience-list-api-openapi.yml
  format: yaml
  label: Push Audience List API
  slug: push-audience-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-audience-list-api-openapi.yml
- filename: push-campaigns-api-openapi.yml
  format: yaml
  label: Push Campaigns API
  slug: push-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-campaigns-api-openapi.yml
- filename: push-company-api-openapi.yml
  format: yaml
  label: Push Company API
  slug: push-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-company-api-openapi.yml
- filename: push-company-custom-fields-api-openapi.yml
  format: yaml
  label: Push Company custom fields API
  slug: push-company-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-company-custom-fields-api-openapi.yml
- filename: push-contact-api-openapi.yml
  format: yaml
  label: Push Contact API
  slug: push-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-contact-api-openapi.yml
- filename: push-contact-custom-fields-api-openapi.yml
  format: yaml
  label: Push Contact Custom fields API
  slug: push-contact-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-contact-custom-fields-api-openapi.yml
- filename: push-coupon-lists-api-openapi.yml
  format: yaml
  label: Push Coupon lists API
  slug: push-coupon-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-coupon-lists-api-openapi.yml
- filename: push-deliveries-api-openapi.yml
  format: yaml
  label: Push Deliveries API
  slug: push-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-deliveries-api-openapi.yml
- filename: push-hotel-data-api-openapi.yml
  format: yaml
  label: Push Hotel Data API
  slug: push-hotel-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-hotel-data-api-openapi.yml
- filename: push-hotel-data-custom-fields-api-openapi.yml
  format: yaml
  label: Push Hotel Data custom fields API
  slug: push-hotel-data-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-hotel-data-custom-fields-api-openapi.yml
- filename: push-product-api-openapi.yml
  format: yaml
  label: Push Product API
  slug: push-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-product-api-openapi.yml
- filename: push-product-custom-fields-api-openapi.yml
  format: yaml
  label: Push Product custom fields API
  slug: push-product-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-product-custom-fields-api-openapi.yml
- filename: push-purchase-api-openapi.yml
  format: yaml
  label: Push Purchase API
  slug: push-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-purchase-api-openapi.yml
- filename: push-sync-data-api-openapi.yml
  format: yaml
  label: Push Sync Data API
  slug: push-sync-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push/openapi/push-sync-data-api-openapi.yml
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
  domain: pushtech.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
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
  domain: cendyncrm.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: pushtech.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 01:02:34 2027 GMT
  host: developers.cendyncrm.com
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
- cert_expires: Feb 28 08:32:36 2027 GMT
  host: api.eu.cendyncrm.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Push Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Push, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Push
provider_slug: push
slug: push-domain-security
source_filename: push-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pushtech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: false\n- host: developers.cendyncrm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:02:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eu.cendyncrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:32:36 2027 GMT\n  hsts: null\ndomains:\n- domain: pushtech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: cendyncrm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/push/security/push-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Customer Data Platform
- Marketing Automation
- Hospitality
- Hotels
- Guest Experience
- Email
- SMS
- Push Notifications
- Webhook
- Segmentation
---
