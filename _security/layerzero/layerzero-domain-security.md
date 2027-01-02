---
api_specs:
- filename: layerzero-discovery-api-openapi.yml
  format: yaml
  label: LayerZero Discovery API
  slug: layerzero-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layerzero/openapi/layerzero-discovery-api-openapi.yml
- filename: layerzero-messages-api-openapi.yml
  format: yaml
  label: LayerZero Messages API
  slug: layerzero-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layerzero/openapi/layerzero-messages-api-openapi.yml
- filename: layerzero-ofts-api-openapi.yml
  format: yaml
  label: LayerZero Ofts API
  slug: layerzero-ofts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layerzero/openapi/layerzero-ofts-api-openapi.yml
- filename: layerzero-transfer-api-openapi.yml
  format: yaml
  label: LayerZero Transfer API
  slug: layerzero-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layerzero/openapi/layerzero-transfer-api-openapi.yml
- filename: layerzero-open-api-api-openapi.yml
  format: yaml
  label: LayerZero Open API
  slug: layerzero-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layerzero/openapi/layerzero-open-api-api-openapi.yml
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
  domain: layerzero.network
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
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: layerzero-api.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 06:50:23 2027 GMT
  host: layerzero.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 03:54:02 2027 GMT
  host: docs.layerzero.network
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: transfer.layerzero-api.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LayerZero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LayerZero, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LayerZero
provider_slug: layerzero
slug: layerzero-domain-security
source_filename: layerzero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: layerzero.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:50:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.layerzero.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 03:54:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: transfer.layerzero-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: layerzero.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: layerzero-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/layerzero/security/layerzero-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Cross-Chain
- Omnichain
- Interoperability
- Web3
- DeFi
- Messaging
- Token Transfers
---
