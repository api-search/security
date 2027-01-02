---
api_specs:
- filename: nexi-build-api-openapi.yml
  format: yaml
  label: Nexi Build API
  slug: nexi-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexi/openapi/nexi-build-api-openapi.yml
- filename: nexi-contract-api-openapi.yml
  format: yaml
  label: Nexi Contract API
  slug: nexi-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexi/openapi/nexi-contract-api-openapi.yml
- filename: nexi-contracts-api-openapi.yml
  format: yaml
  label: Nexi Contracts API
  slug: nexi-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexi/openapi/nexi-contracts-api-openapi.yml
- filename: nexi-nexi-api-api-openapi.yml
  format: yaml
  label: Nexi Nexi API
  slug: nexi-nexi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexi/openapi/nexi-nexi-api-api-openapi.yml
- filename: nexi-operations-api-openapi.yml
  format: yaml
  label: Nexi Operations API
  slug: nexi-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexi/openapi/nexi-operations-api-openapi.yml
- filename: nexi-orders-api-openapi.yml
  format: yaml
  label: Nexi Orders API
  slug: nexi-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexi/openapi/nexi-orders-api-openapi.yml
- filename: nexi-paybylink-api-openapi.yml
  format: yaml
  label: Nexi Paybylink API
  slug: nexi-paybylink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexi/openapi/nexi-paybylink-api-openapi.yml
- filename: nexi-payment-methods-api-openapi.yml
  format: yaml
  label: Nexi Payment Methods API
  slug: nexi-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexi/openapi/nexi-payment-methods-api-openapi.yml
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
  domain: nexigroup.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb  1 07:21:32 2027 GMT
  host: www.nexigroup.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 13 23:59:59 2027 GMT
  host: developer.nexigroup.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 23 13:56:10 2027 GMT
  host: xpaysandbox.nexigroup.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nexi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nexi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nexi
provider_slug: nexi
slug: nexi-domain-security
source_filename: nexi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nexigroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  1 07:21:32 2027 GMT\n  hsts: false\n- host: developer.nexigroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: xpaysandbox.nexigroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 23 13:56:10 2027 GMT\n  hsts: null\ndomains:\n- domain: nexigroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nexi/security/nexi-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Payments
- Fintech
- Europe
---
