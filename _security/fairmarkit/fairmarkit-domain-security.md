---
api_specs:
- filename: fairmarkit-business-units-api-openapi.yml
  format: yaml
  label: Fairmarkit Business Units API
  slug: fairmarkit-business-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-business-units-api-openapi.yml
- filename: fairmarkit-categories-api-openapi.yml
  format: yaml
  label: Fairmarkit Categories API
  slug: fairmarkit-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-categories-api-openapi.yml
- filename: fairmarkit-data-exports-api-openapi.yml
  format: yaml
  label: Fairmarkit Data Exports API
  slug: fairmarkit-data-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-data-exports-api-openapi.yml
- filename: fairmarkit-data-fields-api-openapi.yml
  format: yaml
  label: Fairmarkit Data Fields API
  slug: fairmarkit-data-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-data-fields-api-openapi.yml
- filename: fairmarkit-erp-systems-api-openapi.yml
  format: yaml
  label: Fairmarkit ERP Systems API
  slug: fairmarkit-erp-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-erp-systems-api-openapi.yml
- filename: fairmarkit-event-api-openapi.yml
  format: yaml
  label: Fairmarkit Event API
  slug: fairmarkit-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-event-api-openapi.yml
- filename: fairmarkit-file-attachments-api-openapi.yml
  format: yaml
  label: Fairmarkit File attachments API
  slug: fairmarkit-file-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-file-attachments-api-openapi.yml
- filename: fairmarkit-identity-api-openapi.yml
  format: yaml
  label: Fairmarkit Identity API
  slug: fairmarkit-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-identity-api-openapi.yml
- filename: fairmarkit-price-books-api-openapi.yml
  format: yaml
  label: Fairmarkit Price Books API
  slug: fairmarkit-price-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-price-books-api-openapi.yml
- filename: fairmarkit-purchase-orders-api-openapi.yml
  format: yaml
  label: Fairmarkit Purchase Orders API
  slug: fairmarkit-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-purchase-orders-api-openapi.yml
- filename: fairmarkit-requests-api-openapi.yml
  format: yaml
  label: Fairmarkit Requests API
  slug: fairmarkit-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-requests-api-openapi.yml
- filename: fairmarkit-responses-api-openapi.yml
  format: yaml
  label: Fairmarkit Responses API
  slug: fairmarkit-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-responses-api-openapi.yml
- filename: fairmarkit-rfp-api-openapi.yml
  format: yaml
  label: Fairmarkit RFP API
  slug: fairmarkit-rfp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-rfp-api-openapi.yml
- filename: fairmarkit-rfq-api-openapi.yml
  format: yaml
  label: Fairmarkit RFQ API
  slug: fairmarkit-rfq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-rfq-api-openapi.yml
- filename: fairmarkit-schema-api-openapi.yml
  format: yaml
  label: Fairmarkit Schema API
  slug: fairmarkit-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-schema-api-openapi.yml
- filename: fairmarkit-supplier-api-openapi.yml
  format: yaml
  label: Fairmarkit Supplier API
  slug: fairmarkit-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-supplier-api-openapi.yml
- filename: fairmarkit-uom-api-openapi.yml
  format: yaml
  label: Fairmarkit UOM API
  slug: fairmarkit-uom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-uom-api-openapi.yml
- filename: fairmarkit-user-profiles-api-openapi.yml
  format: yaml
  label: Fairmarkit User Profiles API
  slug: fairmarkit-user-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairmarkit/openapi/fairmarkit-user-profiles-api-openapi.yml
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
  domain: fairmarkit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 25 22:13:41 2027 GMT
  host: www.fairmarkit.com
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
- cert_expires: Jan 30 05:47:56 2027 GMT
  host: developers.fairmarkit.com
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
- cert_expires: May 19 23:59:59 2027 GMT
  host: staging.fairmarkit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fairmarkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fairmarkit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fairmarkit
provider_slug: fairmarkit
slug: fairmarkit-domain-security
source_filename: fairmarkit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fairmarkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 22:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.fairmarkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 05:47:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: staging.fairmarkit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fairmarkit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fairmarkit/security/fairmarkit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Procurement
- Sourcing
- Supply Chain
- Purchasing
- Suppliers
- RFQ
- RFP
- Spend Management
- Webhook
---
