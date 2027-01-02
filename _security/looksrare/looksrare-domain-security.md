---
api_specs:
- filename: looksrare-collections-api-openapi.yml
  format: yaml
  label: LooksRare Collections API
  slug: looksrare-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looksrare/openapi/looksrare-collections-api-openapi.yml
- filename: looksrare-events-api-openapi.yml
  format: yaml
  label: LooksRare Events API
  slug: looksrare-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looksrare/openapi/looksrare-events-api-openapi.yml
- filename: looksrare-orders-api-openapi.yml
  format: yaml
  label: LooksRare Orders API
  slug: looksrare-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looksrare/openapi/looksrare-orders-api-openapi.yml
- filename: looksrare-seaport-api-openapi.yml
  format: yaml
  label: LooksRare Seaport API
  slug: looksrare-seaport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looksrare/openapi/looksrare-seaport-api-openapi.yml
- filename: looksrare-tokens-api-openapi.yml
  format: yaml
  label: LooksRare Tokens API
  slug: looksrare-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looksrare/openapi/looksrare-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: looksrare.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: looksrare.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 21:54:36 2027 GMT
  host: looksrare.org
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
- cert_expires: Feb 14 06:28:38 2027 GMT
  host: looksrare.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 21:54:36 2027 GMT
  host: api.looksrare.org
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
name: LooksRare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LooksRare, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: LooksRare
provider_slug: looksrare
slug: looksrare-domain-security
source_filename: looksrare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: looksrare.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:54:36 2027 GMT\n  hsts: null\n- host: looksrare.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:28:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.looksrare.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:54:36 2027 GMT\n  hsts: null\ndomains:\n- domain: looksrare.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: looksrare.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/looksrare/security/looksrare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- NFT
- Marketplace
- Ethereum
- Web3
- Order
- Collection
- Tokens
- Event
- ERC-721
- ERC-1155
- Seaport
- Community
---
