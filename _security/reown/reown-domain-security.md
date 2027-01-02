---
api_specs:
- filename: reown-asyncapi.yml
  format: yaml
  label: WalletConnect Relay (SDK-mediated)
  slug: walletconnect-protocol
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/reown/asyncapi/reown-asyncapi.yml
- filename: reown-chains-api-openapi.yml
  format: yaml
  label: Reown Chains API
  slug: reown-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reown/openapi/reown-chains-api-openapi.yml
- filename: reown-listings-api-openapi.yml
  format: yaml
  label: Reown Listings API
  slug: reown-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reown/openapi/reown-listings-api-openapi.yml
- filename: reown-logos-api-openapi.yml
  format: yaml
  label: Reown Logos API
  slug: reown-logos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reown/openapi/reown-logos-api-openapi.yml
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
  domain: reown.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - notion
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: web3modal.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 11:53:21 2027 GMT
  host: reown.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 03:18:21 2027 GMT
  host: docs.reown.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 00:15:37 2027 GMT
  host: api.web3modal.org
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reown Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reown, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Reown
provider_slug: reown
slug: reown-domain-security
source_filename: reown-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reown.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:53:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.reown.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 03:18:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.web3modal.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:15:37 2027 GMT\n  hsts: null\ndomains:\n- domain: reown.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: web3modal.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reown/security/reown-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web3
- Wallets
- Wallet Connect
- App Kit
- RPC
- Real-Time
---
