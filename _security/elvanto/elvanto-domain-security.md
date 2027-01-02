---
api_specs:
- filename: elvanto-accounts-api-openapi.yml
  format: yaml
  label: Elvanto Accounts API
  slug: elvanto-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-accounts-api-openapi.yml
- filename: elvanto-accounts-list-all-api-openapi.yml
  format: yaml
  label: Elvanto Accounts List All API
  slug: elvanto-accounts-list-all-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-accounts-list-all-api-openapi.yml
- filename: elvanto-accounts-list-api-openapi.yml
  format: yaml
  label: Elvanto Accounts List API
  slug: elvanto-accounts-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-accounts-list-api-openapi.yml
- filename: elvanto-charge-once-api-openapi.yml
  format: yaml
  label: Elvanto Charge Once API
  slug: elvanto-charge-once-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-charge-once-api-openapi.yml
- filename: elvanto-charges-api-openapi.yml
  format: yaml
  label: Elvanto Charges API
  slug: elvanto-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-charges-api-openapi.yml
- filename: elvanto-charges-list-api-openapi.yml
  format: yaml
  label: Elvanto Charges List API
  slug: elvanto-charges-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-charges-list-api-openapi.yml
- filename: elvanto-organizations-api-openapi.yml
  format: yaml
  label: Elvanto Organizations API
  slug: elvanto-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-organizations-api-openapi.yml
- filename: elvanto-organizations-list-api-openapi.yml
  format: yaml
  label: Elvanto Organizations List API
  slug: elvanto-organizations-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-organizations-list-api-openapi.yml
- filename: elvanto-payment-methods-api-openapi.yml
  format: yaml
  label: Elvanto Payment Methods API
  slug: elvanto-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-payment-methods-api-openapi.yml
- filename: elvanto-payment-methods-list-api-openapi.yml
  format: yaml
  label: Elvanto Payment Methods List API
  slug: elvanto-payment-methods-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-payment-methods-list-api-openapi.yml
- filename: elvanto-recurring-api-openapi.yml
  format: yaml
  label: Elvanto Recurring API
  slug: elvanto-recurring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-recurring-api-openapi.yml
- filename: elvanto-recurring-list-api-openapi.yml
  format: yaml
  label: Elvanto Recurring List API
  slug: elvanto-recurring-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-recurring-list-api-openapi.yml
- filename: elvanto-refunds-api-openapi.yml
  format: yaml
  label: Elvanto Refunds API
  slug: elvanto-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elvanto/openapi/elvanto-refunds-api-openapi.yml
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
  domain: elvanto.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tithelydev.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: elvanto.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: tithelydev.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Elvanto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elvanto, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Elvanto
provider_slug: elvanto
slug: elvanto-domain-security
source_filename: elvanto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elvanto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: false\n- host: tithelydev.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: elvanto.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tithelydev.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elvanto/security/elvanto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Church Management
- Software
- Software-as-a-Service
- Cloud
- Non-Profit
---
