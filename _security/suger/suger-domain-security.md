---
api_specs:
- filename: suger-billing-api-openapi.yml
  format: yaml
  label: Suger Billing API
  slug: suger-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-billing-api-openapi.yml
- filename: suger-buyer-api-openapi.yml
  format: yaml
  label: Suger Buyer API
  slug: suger-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-buyer-api-openapi.yml
- filename: suger-contact-api-openapi.yml
  format: yaml
  label: Suger Contact API
  slug: suger-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-contact-api-openapi.yml
- filename: suger-entitlement-api-openapi.yml
  format: yaml
  label: Suger Entitlement API
  slug: suger-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-entitlement-api-openapi.yml
- filename: suger-metering-api-openapi.yml
  format: yaml
  label: Suger Metering API
  slug: suger-metering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-metering-api-openapi.yml
- filename: suger-notification-api-openapi.yml
  format: yaml
  label: Suger Notification API
  slug: suger-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-notification-api-openapi.yml
- filename: suger-offer-api-openapi.yml
  format: yaml
  label: Suger Offer API
  slug: suger-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-offer-api-openapi.yml
- filename: suger-product-api-openapi.yml
  format: yaml
  label: Suger Product API
  slug: suger-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-product-api-openapi.yml
- filename: suger-report-api-openapi.yml
  format: yaml
  label: Suger Report API
  slug: suger-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-report-api-openapi.yml
- filename: suger-support-api-openapi.yml
  format: yaml
  label: Suger Support API
  slug: suger-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-support-api-openapi.yml
- filename: suger-org-api-openapi.yml
  format: yaml
  label: Suger Org API
  slug: suger-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suger/openapi/suger-org-api-openapi.yml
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
  dnssec_validated: false
  domain: suger.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: suger.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 20:53:31 2027 GMT
  host: www.suger.io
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
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.suger.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Suger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suger, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Suger
provider_slug: suger
slug: suger-domain-security
source_filename: suger-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.suger.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:53:31 2027 GMT\n  hsts: false\n- host: api.suger.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: suger.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: suger.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suger/security/suger-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud Marketplace
- Go-To-Market
- Software-as-a-Service
- Billing
- Entitlements
- Revenue
- Co-Sell
- Usage-Based Billing
---
