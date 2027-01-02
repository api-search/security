---
api_specs:
- filename: lbank-account-api-openapi.yml
  format: yaml
  label: LBank Account API
  slug: lbank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lbank/openapi/lbank-account-api-openapi.yml
- filename: lbank-market-data-api-openapi.yml
  format: yaml
  label: LBank Market Data API
  slug: lbank-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lbank/openapi/lbank-market-data-api-openapi.yml
- filename: lbank-orders-api-openapi.yml
  format: yaml
  label: LBank Orders API
  slug: lbank-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lbank/openapi/lbank-orders-api-openapi.yml
- filename: lbank-wallet-api-openapi.yml
  format: yaml
  label: LBank Wallet API
  slug: lbank-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lbank/openapi/lbank-wallet-api-openapi.yml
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
  domain: lbank.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lbkex.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 00:47:19 2027 GMT
  host: www.lbank.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: www.lbkex.net
  https: false
  https_record:
    present: false
- cert_expires: Mar  3 05:36:05 2027 GMT
  host: api.lbkex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LBank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LBank, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: LBank
provider_slug: lbank
slug: lbank-domain-security
source_filename: lbank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lbank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:47:19 2027 GMT\n  hsts: false\n- host: www.lbkex.net\n  https_record:\n    present: false\n  https: false\n- host: api.lbkex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  3 05:36:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lbank.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lbkex.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n\
  \  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lbank/security/lbank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Exchange
- Trading
- Market Data
- Finance
- Blockchain
---
