---
api_specs:
- filename: efi-bank-authorization-api-openapi.yml
  format: yaml
  label: Efí Authorization API
  slug: efi-bank-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/efi-bank/openapi/efi-bank-authorization-api-openapi.yml
- filename: efi-bank-carn-api-openapi.yml
  format: yaml
  label: Efí Carnê API
  slug: efi-bank-carn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/efi-bank/openapi/efi-bank-carn-api-openapi.yml
- filename: efi-bank-cobran-as-api-openapi.yml
  format: yaml
  label: Efí Cobranças API
  slug: efi-bank-cobran-as-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/efi-bank/openapi/efi-bank-cobran-as-api-openapi.yml
- filename: efi-bank-open-finance-api-openapi.yml
  format: yaml
  label: Efí Open Finance API
  slug: efi-bank-open-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/efi-bank/openapi/efi-bank-open-finance-api-openapi.yml
- filename: efi-bank-pix-charges-api-openapi.yml
  format: yaml
  label: Efí Pix Charges API
  slug: efi-bank-pix-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/efi-bank/openapi/efi-bank-pix-charges-api-openapi.yml
- filename: efi-bank-pix-payments-api-openapi.yml
  format: yaml
  label: Efí Pix Payments API
  slug: efi-bank-pix-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/efi-bank/openapi/efi-bank-pix-payments-api-openapi.yml
- filename: efi-bank-pix-webhooks-api-openapi.yml
  format: yaml
  label: Efí Pix Webhooks API
  slug: efi-bank-pix-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/efi-bank/openapi/efi-bank-pix-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sejaefi.com.br
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: efipay.com.br
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Feb  7 15:19:50 2027 GMT
  host: sejaefi.com.br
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
- cert_expires: Feb 11 04:11:18 2027 GMT
  host: dev.efipay.com.br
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
- cert_expires: May 27 19:28:21 2027 GMT
  host: pix.api.efipay.com.br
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
name: Efí Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Efí, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Efí
provider_slug: efi-bank
slug: efi-bank-domain-security
source_filename: efi-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sejaefi.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 15:19:50 2027 GMT\n  hsts: null\n- host: dev.efipay.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:11:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pix.api.efipay.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 19:28:21 2027 GMT\n  hsts: null\ndomains:\n- domain: sejaefi.com.br\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n \
  \ - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: efipay.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/efi-bank/security/efi-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Pix
- Boleto
- Banking
- Brazil
- Latin America
- Charges
- Digital Account
- Financial Infrastructure
- Fintech
---
