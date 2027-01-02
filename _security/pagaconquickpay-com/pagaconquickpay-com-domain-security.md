---
api_specs:
- filename: pagaconquickpay-com-cobros-api-openapi.yml
  format: yaml
  label: QuickPay Cobros API
  slug: pagaconquickpay-com-cobros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-cobros-api-openapi.yml
- filename: pagaconquickpay-com-configuraci-n-api-openapi.yml
  format: yaml
  label: QuickPay Configuración API
  slug: pagaconquickpay-com-configuraci-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-configuraci-n-api-openapi.yml
- filename: pagaconquickpay-com-consultas-api-openapi.yml
  format: yaml
  label: QuickPay Consultas API
  slug: pagaconquickpay-com-consultas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-consultas-api-openapi.yml
- filename: pagaconquickpay-com-links-de-cobro-api-openapi.yml
  format: yaml
  label: QuickPay Links de cobro API
  slug: pagaconquickpay-com-links-de-cobro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-links-de-cobro-api-openapi.yml
- filename: pagaconquickpay-com-onboarding-api-openapi.yml
  format: yaml
  label: QuickPay Onboarding API
  slug: pagaconquickpay-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-onboarding-api-openapi.yml
- filename: pagaconquickpay-com-pagos-api-openapi.yml
  format: yaml
  label: QuickPay Pagos API
  slug: pagaconquickpay-com-pagos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-pagos-api-openapi.yml
- filename: pagaconquickpay-com-webhooks-api-openapi.yml
  format: yaml
  label: QuickPay Webhooks API
  slug: pagaconquickpay-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-webhooks-api-openapi.yml
- filename: pagaconquickpay-com-whatsapp-flows-kit-t2-api-openapi.yml
  format: yaml
  label: QuickPay WhatsApp Flows (Kit T2) API
  slug: pagaconquickpay-com-whatsapp-flows-kit-t2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagaconquickpay-com/openapi/pagaconquickpay-com-whatsapp-flows-kit-t2-api-openapi.yml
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
  domain: pagaconquickpay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 03:14:44 2027 GMT
  host: pagaconquickpay.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 10 03:14:44 2027 GMT
  host: docs.pagaconquickpay.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 10 03:14:44 2027 GMT
  host: pay.pagaconquickpay.com
  hsts: true
  hsts_max_age: 15552000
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
name: QuickPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuickPay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: QuickPay
provider_slug: pagaconquickpay-com
slug: pagaconquickpay-com-domain-security
source_filename: pagaconquickpay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pagaconquickpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 03:14:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.pagaconquickpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 03:14:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: pay.pagaconquickpay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 03:14:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pagaconquickpay.com\n  dnssec: false\n  caa: []\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pagaconquickpay-com/security/pagaconquickpay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Venezuela
- WhatsApp
- QR
---
