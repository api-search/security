---
api_specs:
- filename: the-bank-of-london-accounts-api-openapi.yml
  format: yaml
  label: The Bank of London Accounts API
  slug: the-bank-of-london-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-accounts-api-openapi.yml
- filename: the-bank-of-london-confirmation-of-payee-api-openapi.yml
  format: yaml
  label: The Bank of London Confirmation of Payee API
  slug: the-bank-of-london-confirmation-of-payee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-confirmation-of-payee-api-openapi.yml
- filename: the-bank-of-london-customer-management-api-openapi.yml
  format: yaml
  label: The Bank of London Customer Management API
  slug: the-bank-of-london-customer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-customer-management-api-openapi.yml
- filename: the-bank-of-london-mandates-direct-debits-api-openapi.yml
  format: yaml
  label: The Bank of London Mandates (Direct Debits) API
  slug: the-bank-of-london-mandates-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-mandates-direct-debits-api-openapi.yml
- filename: the-bank-of-london-payments-v2-api-openapi.yml
  format: yaml
  label: The Bank of London Payments V2 API
  slug: the-bank-of-london-payments-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-payments-v2-api-openapi.yml
- filename: the-bank-of-london-standing-orders-api-openapi.yml
  format: yaml
  label: The Bank of London Standing Orders API
  slug: the-bank-of-london-standing-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-standing-orders-api-openapi.yml
- filename: the-bank-of-london-statements-api-openapi.yml
  format: yaml
  label: The Bank of London Statements API
  slug: the-bank-of-london-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-statements-api-openapi.yml
- filename: the-bank-of-london-transactions-api-openapi.yml
  format: yaml
  label: The Bank of London Transactions API
  slug: the-bank-of-london-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-transactions-api-openapi.yml
- filename: the-bank-of-london-virtual-account-management-api-openapi.yml
  format: yaml
  label: The Bank of London Virtual Account Management API
  slug: the-bank-of-london-virtual-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-virtual-account-management-api-openapi.yml
- filename: the-bank-of-london-webhook-management-api-openapi.yml
  format: yaml
  label: The Bank of London Webhook Management API
  slug: the-bank-of-london-webhook-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bank-of-london/openapi/the-bank-of-london-webhook-management-api-openapi.yml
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
  domain: bankoflondon.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - notion
- bimi: false
  caa:
  - 0 issue "actalis.it"
  - 0 issue "d-trust.net"
  - 0 issue "letsencrypt.org"
  - 0 issue "comodoca.com"
  - 0 issuewild "rapidssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: saltedge.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Feb  2 01:06:55 2027 GMT
  host: www.bankoflondon.com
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
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: priora.saltedge.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 11:56:50 2027 GMT
  host: developer.bankoflondon.com
  hsts: true
  hsts_max_age: 0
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The Bank of London Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Bank of London, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Bank of London
provider_slug: the-bank-of-london
slug: the-bank-of-london-domain-security
source_filename: the-bank-of-london-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bankoflondon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 01:06:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: priora.saltedge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.bankoflondon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:56:50 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: bankoflondon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - atlassian\n  - google\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: saltedge.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"actalis.it\"\n  - 0 issue \"d-trust.net\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"comodoca.com\"\n  - 0 issuewild \"rapidssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-bank-of-london/security/the-bank-of-london-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Banking
- Clearing Bank
- Payments
- Banking as a Service
- Embedded Finance
- Open Banking
- PSD2
- Faster Payments
- Financial Services
- United Kingdom
- Virtual Accounts
---
