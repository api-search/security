---
api_specs:
- filename: mynto-no-bank-api-openapi.yml
  format: yaml
  label: Mynto Bank API
  slug: mynto-no-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynto-no/openapi/mynto-no-bank-api-openapi.yml
- filename: mynto-no-invoicing-api-openapi.yml
  format: yaml
  label: Mynto Invoicing API
  slug: mynto-no-invoicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynto-no/openapi/mynto-no-invoicing-api-openapi.yml
- filename: mynto-no-ledger-api-openapi.yml
  format: yaml
  label: Mynto Ledger API
  slug: mynto-no-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynto-no/openapi/mynto-no-ledger-api-openapi.yml
- filename: mynto-no-webhooks-api-openapi.yml
  format: yaml
  label: Mynto Webhooks API
  slug: mynto-no-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynto-no/openapi/mynto-no-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mynto.no
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: encr.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 21:33:42 2027 GMT
  host: www.mynto.no
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 13 15:02:51 2027 GMT
  host: production-mynto-ukmi.encr.app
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mynto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mynto, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Mynto
provider_slug: mynto-no
slug: mynto-no-domain-security
source_filename: mynto-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mynto.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 21:33:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: production-mynto-ukmi.encr.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 15:02:51 2027 GMT\n  hsts: null\ndomains:\n- domain: mynto.no\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: encr.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mynto-no/security/mynto-no-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Accounting
- Automation
- Finance
- Software-as-a-Service
- Norway
---
