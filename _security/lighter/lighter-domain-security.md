---
api_specs:
- filename: lighter-account-api-openapi.yml
  format: yaml
  label: Lighter Account API
  slug: lighter-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-account-api-openapi.yml
- filename: lighter-announcement-api-openapi.yml
  format: yaml
  label: Lighter Announcement API
  slug: lighter-announcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-announcement-api-openapi.yml
- filename: lighter-bridge-api-openapi.yml
  format: yaml
  label: Lighter Bridge API
  slug: lighter-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-bridge-api-openapi.yml
- filename: lighter-candlestick-api-openapi.yml
  format: yaml
  label: Lighter Candlestick API
  slug: lighter-candlestick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-candlestick-api-openapi.yml
- filename: lighter-funding-api-openapi.yml
  format: yaml
  label: Lighter Funding API
  slug: lighter-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-funding-api-openapi.yml
- filename: lighter-info-api-openapi.yml
  format: yaml
  label: Lighter Info API
  slug: lighter-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-info-api-openapi.yml
- filename: lighter-notification-api-openapi.yml
  format: yaml
  label: Lighter Notification API
  slug: lighter-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-notification-api-openapi.yml
- filename: lighter-order-api-openapi.yml
  format: yaml
  label: Lighter Order API
  slug: lighter-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-order-api-openapi.yml
- filename: lighter-referral-api-openapi.yml
  format: yaml
  label: Lighter Referral API
  slug: lighter-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-referral-api-openapi.yml
- filename: lighter-root-api-openapi.yml
  format: yaml
  label: Lighter Root API
  slug: lighter-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-root-api-openapi.yml
- filename: lighter-tokenlist-api-openapi.yml
  format: yaml
  label: Lighter Tokenlist API
  slug: lighter-tokenlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-tokenlist-api-openapi.yml
- filename: lighter-transaction-api-openapi.yml
  format: yaml
  label: Lighter Transaction API
  slug: lighter-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-transaction-api-openapi.yml
- filename: lighter-event-api-openapi.yml
  format: yaml
  label: Lighter Event API
  slug: lighter-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-event-api-openapi.yml
- filename: lighter-portfolio-api-openapi.yml
  format: yaml
  label: Lighter Portfolio API
  slug: lighter-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-portfolio-api-openapi.yml
- filename: lighter-updown-api-openapi.yml
  format: yaml
  label: Lighter Updown API
  slug: lighter-updown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighter/openapi/lighter-updown-api-openapi.yml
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
  domain: lighter.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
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
  domain: elliot.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: lighter.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: apidocs.lighter.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: mainnet.zklighter.elliot.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lighter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lighter, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lighter
provider_slug: lighter
slug: lighter-domain-security
source_filename: lighter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lighter.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.lighter.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mainnet.zklighter.elliot.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: lighter.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: elliot.ai\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lighter/security/lighter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trading
- Cryptocurrency
- Decentralized Finance
- Perpetual Futures
- Exchange
- Blockchain
- Zero Knowledge
- Market Data
- WebSocket
- Real-Time
---
