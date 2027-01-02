---
api_specs:
- filename: simplifi-simplifipay-auth-api-openapi.yml
  format: yaml
  label: Simplifi/Simplifipay Auth API
  slug: simplifi-simplifipay-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifi-simplifipay/openapi/simplifi-simplifipay-auth-api-openapi.yml
- filename: simplifi-simplifipay-card-api-openapi.yml
  format: yaml
  label: Simplifi/Simplifipay Card API
  slug: simplifi-simplifipay-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifi-simplifipay/openapi/simplifi-simplifipay-card-api-openapi.yml
- filename: simplifi-simplifipay-card-program-api-openapi.yml
  format: yaml
  label: Simplifi/Simplifipay Card Program API
  slug: simplifi-simplifipay-card-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifi-simplifipay/openapi/simplifi-simplifipay-card-program-api-openapi.yml
- filename: simplifi-simplifipay-fee-api-openapi.yml
  format: yaml
  label: Simplifi/Simplifipay Fee API
  slug: simplifi-simplifipay-fee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifi-simplifipay/openapi/simplifi-simplifipay-fee-api-openapi.yml
- filename: simplifi-simplifipay-funding-source-api-openapi.yml
  format: yaml
  label: Simplifi/Simplifipay Funding Source API
  slug: simplifi-simplifipay-funding-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifi-simplifipay/openapi/simplifi-simplifipay-funding-source-api-openapi.yml
- filename: simplifi-simplifipay-transaction-api-openapi.yml
  format: yaml
  label: Simplifi/Simplifipay Transaction API
  slug: simplifi-simplifipay-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifi-simplifipay/openapi/simplifi-simplifipay-transaction-api-openapi.yml
- filename: simplifi-simplifipay-user-api-openapi.yml
  format: yaml
  label: Simplifi/Simplifipay User API
  slug: simplifi-simplifipay-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifi-simplifipay/openapi/simplifi-simplifipay-user-api-openapi.yml
- filename: simplifi-simplifipay-webhook-api-openapi.yml
  format: yaml
  label: Simplifi/Simplifipay Webhook API
  slug: simplifi-simplifipay-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifi-simplifipay/openapi/simplifi-simplifipay-webhook-api-openapi.yml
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
  domain: simplifipay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb  9 14:04:00 2027 GMT
  host: simplifipay.com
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
- cert_expires: Feb 15 00:03:42 2027 GMT
  host: apidoc.simplifipay.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 07:05:27 2027 GMT
  host: uat-lb.simplifipay.com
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
name: Simplifipay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simplifipay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Simplifipay
provider_slug: simplifi-simplifipay
slug: simplifi-simplifipay-domain-security
source_filename: simplifi-simplifipay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simplifipay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:04:00 2027 GMT\n  hsts: false\n- host: apidoc.simplifipay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:03:42 2027 GMT\n  hsts: false\n- host: uat-lb.simplifipay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:05:27 2027 GMT\n  hsts: null\ndomains:\n- domain: simplifipay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplifi-simplifipay/security/simplifi-simplifipay-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cards
- Card Issuing
- Virtual Cards
- Fintech
- Payments
- Banking as a Service
- Embedded Finance
- GCC
- Webhook
---
