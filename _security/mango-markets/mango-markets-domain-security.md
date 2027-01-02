---
api_specs:
- filename: mango-markets-feeds-asyncapi.yml
  format: yaml
  label: Mango v4 Fills Feed
  slug: fills-feed
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/mango-markets/asyncapi/mango-markets-feeds-asyncapi.yml
- filename: mango-markets-feeds-asyncapi.yml
  format: yaml
  label: Mango v4 Orderbook Feed
  slug: orderbook-feed
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/mango-markets/asyncapi/mango-markets-feeds-asyncapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: mango.markets
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mngo.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: mango.markets
  https: false
  https_record:
    present: false
- cert_expires: Jan 22 02:22:47 2027 GMT
  host: fills.mngo.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 02:22:47 2027 GMT
  host: orderbook.mngo.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mango Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mango Markets, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Mango Markets
provider_slug: mango-markets
slug: mango-markets-domain-security
source_filename: mango-markets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mango.markets\n  https_record:\n    present: false\n  https: false\n- host: fills.mngo.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 02:22:47 2027 GMT\n  hsts: null\n- host: orderbook.mngo.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 02:22:47 2027 GMT\n  hsts: null\ndomains:\n- domain: mango.markets\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mngo.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mango-markets/security/mango-markets-domain-security.yml
summary_line: TLSv1.3
tags:
- Cryptocurrency
- DeFi
- Decentralized Exchange
- Perpetual Futures
- Spot
- Margin
- Order Book
- Fills
- Market Data
- WebSocket
- Solana
---
