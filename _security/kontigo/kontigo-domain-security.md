---
api_specs:
- filename: kontigo-customer-api-openapi.yml
  format: yaml
  label: Kontigo Customer API
  slug: kontigo-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontigo/openapi/kontigo-customer-api-openapi.yml
- filename: kontigo-transfer-api-openapi.yml
  format: yaml
  label: Kontigo Transfer API
  slug: kontigo-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontigo/openapi/kontigo-transfer-api-openapi.yml
- filename: kontigo-bank-account-api-openapi.yml
  format: yaml
  label: Kontigo Bank Account API
  slug: kontigo-bank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontigo/openapi/kontigo-bank-account-api-openapi.yml
- filename: kontigo-exchange-rates-api-openapi.yml
  format: yaml
  label: Kontigo Exchange Rates API
  slug: kontigo-exchange-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontigo/openapi/kontigo-exchange-rates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kontigo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kontigo.lat
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 18:44:46 2027 GMT
  host: www.kontigo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 02:34:04 2027 GMT
  host: docs.kontigo.lat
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
- cert_expires: Feb 20 02:56:19 2027 GMT
  host: api.kontigo.lat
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
name: Kontigo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kontigo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kontigo
provider_slug: kontigo
slug: kontigo-domain-security
source_filename: kontigo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kontigo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:44:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kontigo.lat\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:34:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kontigo.lat\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:56:19 2027 GMT\n  hsts: null\ndomains:\n- domain: kontigo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n\
  \  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n- domain: kontigo.lat\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kontigo/security/kontigo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Neobank
- Stablecoins
- USDC
- Payments
- Latin America
- Y Combinator
---
