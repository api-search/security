---
api_specs:
- filename: orderly-network-admin-api-openapi.yml
  format: yaml
  label: Orderly Network Admin API
  slug: orderly-network-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderly-network/openapi/orderly-network-admin-api-openapi.yml
- filename: orderly-network-client-api-openapi.yml
  format: yaml
  label: Orderly Network Client API
  slug: orderly-network-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderly-network/openapi/orderly-network-client-api-openapi.yml
- filename: orderly-network-private-api-openapi.yml
  format: yaml
  label: Orderly Network Private API
  slug: orderly-network-private-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderly-network/openapi/orderly-network-private-api-openapi.yml
- filename: orderly-network-public-api-openapi.yml
  format: yaml
  label: Orderly Network Public API
  slug: orderly-network-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderly-network/openapi/orderly-network-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orderly.network
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orderly.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 11:55:23 2027 GMT
  host: orderly.network
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 04:12:00 2027 GMT
  host: api.orderly.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 17:26:32 2027 GMT
  host: testnet-api.orderly.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Orderly Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orderly Network, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Orderly Network
provider_slug: orderly-network
slug: orderly-network-domain-security
source_filename: orderly-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orderly.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:55:23 2027 GMT\n  hsts: false\n- host: api.orderly.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 04:12:00 2027 GMT\n  hsts: false\n- host: testnet-api.orderly.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:26:32 2027 GMT\n  hsts: false\ndomains:\n- domain: orderly.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: orderly.org\n  dnssec: false\n \
  \ dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orderly-network/security/orderly-network-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cryptocurrency
- DeFi
- Trading
- Perpetual Futures
- Derivatives
- Order Book
- Web3
- Blockchain
- Liquidity
- Real-Time
---
