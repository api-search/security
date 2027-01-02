---
api_specs:
- filename: crm-bonus-auth-api-openapi.yml
  format: yaml
  label: CRM Bonus Auth API
  slug: crm-bonus-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-auth-api-openapi.yml
- filename: crm-bonus-blocked-api-openapi.yml
  format: yaml
  label: CRM Bonus Blocked API
  slug: crm-bonus-blocked-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-blocked-api-openapi.yml
- filename: crm-bonus-cashback-api-openapi.yml
  format: yaml
  label: CRM Bonus Cashback API
  slug: crm-bonus-cashback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-cashback-api-openapi.yml
- filename: crm-bonus-customers-api-openapi.yml
  format: yaml
  label: CRM Bonus Customers API
  slug: crm-bonus-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-customers-api-openapi.yml
- filename: crm-bonus-nps-api-openapi.yml
  format: yaml
  label: CRM Bonus Nps API
  slug: crm-bonus-nps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-nps-api-openapi.yml
- filename: crm-bonus-order-items-api-openapi.yml
  format: yaml
  label: CRM Bonus Order Items API
  slug: crm-bonus-order-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-order-items-api-openapi.yml
- filename: crm-bonus-orders-api-openapi.yml
  format: yaml
  label: CRM Bonus Orders API
  slug: crm-bonus-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-orders-api-openapi.yml
- filename: crm-bonus-products-api-openapi.yml
  format: yaml
  label: CRM Bonus Products API
  slug: crm-bonus-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-products-api-openapi.yml
- filename: crm-bonus-sellers-api-openapi.yml
  format: yaml
  label: CRM Bonus Sellers API
  slug: crm-bonus-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-sellers-api-openapi.yml
- filename: crm-bonus-stores-api-openapi.yml
  format: yaml
  label: CRM Bonus Stores API
  slug: crm-bonus-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-stores-api-openapi.yml
- filename: crm-bonus-tag-hits-api-openapi.yml
  format: yaml
  label: CRM Bonus Tag Hits API
  slug: crm-bonus-tag-hits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-tag-hits-api-openapi.yml
- filename: crm-bonus-tag-ids-api-openapi.yml
  format: yaml
  label: CRM Bonus Tag Ids API
  slug: crm-bonus-tag-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-tag-ids-api-openapi.yml
- filename: crm-bonus-tag-interactions-api-openapi.yml
  format: yaml
  label: CRM Bonus Tag Interactions API
  slug: crm-bonus-tag-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crm-bonus/openapi/crm-bonus-tag-interactions-api-openapi.yml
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
  domain: crmbonus.com.br
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: otocrm.com.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
hosts:
- cert_expires: Feb 10 21:51:25 2027 GMT
  host: crmbonus.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 10:05:44 2027 GMT
  host: data-api.otocrm.com.br
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 18 10:05:44 2027 GMT
  host: data-api-hmg.otocrm.com.br
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CRM Bonus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CRM Bonus, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CRM Bonus
provider_slug: crm-bonus
slug: crm-bonus-domain-security
source_filename: crm-bonus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crmbonus.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:51:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data-api.otocrm.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:05:44 2027 GMT\n  hsts: null\n- host: data-api-hmg.otocrm.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:05:44 2027 GMT\n  hsts: null\ndomains:\n- domain: crmbonus.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: otocrm.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crm-bonus/security/crm-bonus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Retail
- Loyalty
- Cashback
- CRM
- Retail Media
- E-Commerce
- Brazil
- WhatsApp
- Customer Data
- Data Ingestion
- Point-of-Sale
- Loyalty & Incentives
- Software-as-a-Service
- Marketing
---
