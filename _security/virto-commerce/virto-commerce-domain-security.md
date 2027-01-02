---
api_specs:
- filename: virto-commerce-catalog-api-openapi.yml
  format: yaml
  label: Virto Commerce Catalog API
  slug: virto-commerce-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-catalog-api-openapi.yml
- filename: virto-commerce-companies-and-contacts-api-openapi.yml
  format: yaml
  label: Virto Commerce Companies and Contacts API
  slug: virto-commerce-companies-and-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-companies-and-contacts-api-openapi.yml
- filename: virto-commerce-inventory-api-openapi.yml
  format: yaml
  label: Virto Commerce Inventory API
  slug: virto-commerce-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-inventory-api-openapi.yml
- filename: virto-commerce-marketing-api-openapi.yml
  format: yaml
  label: Virto Commerce Marketing API
  slug: virto-commerce-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-marketing-api-openapi.yml
- filename: virto-commerce-order-management-api-openapi.yml
  format: yaml
  label: Virto Commerce Order Management API
  slug: virto-commerce-order-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-order-management-api-openapi.yml
- filename: virto-commerce-pricing-api-openapi.yml
  format: yaml
  label: Virto Commerce Pricing API
  slug: virto-commerce-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-pricing-api-openapi.yml
- filename: virto-commerce-quotes-api-openapi.yml
  format: yaml
  label: Virto Commerce Quotes API
  slug: virto-commerce-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-quotes-api-openapi.yml
- filename: virto-commerce-shopping-cart-api-openapi.yml
  format: yaml
  label: Virto Commerce Shopping Cart API
  slug: virto-commerce-shopping-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-shopping-cart-api-openapi.yml
- filename: virto-commerce-store-api-openapi.yml
  format: yaml
  label: Virto Commerce Store API
  slug: virto-commerce-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-store-api-openapi.yml
- filename: virto-commerce-virtocommerce-platform-api-openapi.yml
  format: yaml
  label: Virto Commerce VirtoCommerce Platform API
  slug: virto-commerce-virtocommerce-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-virtocommerce-platform-api-openapi.yml
- filename: virto-commerce-webhooks-api-openapi.yml
  format: yaml
  label: Virto Commerce Webhooks API
  slug: virto-commerce-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-webhooks-api-openapi.yml
- filename: virto-commerce-returns-api-openapi.yml
  format: yaml
  label: Virto Commerce Returns API
  slug: virto-commerce-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-returns-api-openapi.yml
- filename: virto-commerce-event-bus-module-api-openapi.yml
  format: yaml
  label: Virto Commerce Event Bus module API
  slug: virto-commerce-event-bus-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virto-commerce/openapi/virto-commerce-event-bus-module-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: virtocommerce.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: virtocommerce.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 00:07:16 2027 GMT
  host: virtocommerce.com
  hsts: null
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
- cert_expires: Feb 10 22:42:29 2027 GMT
  host: docs.virtocommerce.org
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
- cert_expires: Jan 21 06:22:50 2027 GMT
  host: virtostart-demo-admin.govirto.com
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
name: Virto Commerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Virto Commerce, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Virto Commerce
provider_slug: virto-commerce
slug: virto-commerce-domain-security
source_filename: virto-commerce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: virtocommerce.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:07:16 2027 GMT\n  hsts: null\n- host: docs.virtocommerce.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:42:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: virtostart-demo-admin.govirto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 06:22:50 2027 GMT\n  hsts: null\ndomains:\n- domain: virtocommerce.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: virtocommerce.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virto-commerce/security/virto-commerce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B eCommerce
- Catalog Management
- Order Management
- Pricing
- Inventory
- Shopping Cart
- Customer Management
- Marketing
- Payments
- Shipping
- Subscription
- Headless Commerce
- Open Source
- .NET
- Webhook
- Event-Driven
- CloudEvents
- GraphQL
- Returns
- MCP
- B2B Quotes
---
