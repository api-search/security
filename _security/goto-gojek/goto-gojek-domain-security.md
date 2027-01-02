---
api_specs:
- filename: goto-gojek-tokenization-api-openapi.yml
  format: yaml
  label: GoTo Group (Gojek + Tokopedia) Tokenization API
  slug: goto-gojek-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goto-gojek/openapi/goto-gojek-tokenization-api-openapi.yml
- filename: goto-gojek-transactions-api-openapi.yml
  format: yaml
  label: GoTo Group (Gojek + Tokopedia) Transactions API
  slug: goto-gojek-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goto-gojek/openapi/goto-gojek-transactions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gotocompany.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gojek.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: www.gotocompany.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun  7 23:59:59 2027 GMT
  host: www.gojek.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 23:59:59 2027 GMT
  host: api.gojekapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GoTo Group (Gojek + Tokopedia) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoTo Group (Gojek + Tokopedia), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GoTo Group (Gojek + Tokopedia)
provider_slug: goto-gojek
slug: goto-gojek-domain-security
source_filename: goto-gojek-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gotocompany.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.gojek.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 23:59:59 2027 GMT\n  hsts: null\n- host: api.gojekapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: gotocompany.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: gojek.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goto-gojek/security/goto-gojek-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Super App
- Ride Hailing
- Food Delivery
- Last Mile Delivery
- E-Commerce
- Digital Payments
- Indonesia
- Southeast Asia
- Gojek
- Tokopedia
- Consumer
- On-Demand
- Fintech
- Digital Wallet
- Logistics
- Marketplace
---
