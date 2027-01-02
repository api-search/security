---
api_specs:
- filename: openwallet-foundation-basicmessages-api-openapi.yml
  format: yaml
  label: OpenWallet Foundation Basicmessages API
  slug: openwallet-foundation-basicmessages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwallet-foundation/openapi/openwallet-foundation-basicmessages-api-openapi.yml
- filename: openwallet-foundation-connections-api-openapi.yml
  format: yaml
  label: OpenWallet Foundation Connections API
  slug: openwallet-foundation-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwallet-foundation/openapi/openwallet-foundation-connections-api-openapi.yml
- filename: openwallet-foundation-forward-api-openapi.yml
  format: yaml
  label: OpenWallet Foundation Forward API
  slug: openwallet-foundation-forward-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwallet-foundation/openapi/openwallet-foundation-forward-api-openapi.yml
- filename: openwallet-foundation-issue-credential-api-openapi.yml
  format: yaml
  label: OpenWallet Foundation Issue Credential API
  slug: openwallet-foundation-issue-credential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwallet-foundation/openapi/openwallet-foundation-issue-credential-api-openapi.yml
- filename: openwallet-foundation-present-proof-api-openapi.yml
  format: yaml
  label: OpenWallet Foundation Present Proof API
  slug: openwallet-foundation-present-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwallet-foundation/openapi/openwallet-foundation-present-proof-api-openapi.yml
- filename: openwallet-foundation-ws-api-openapi.yml
  format: yaml
  label: OpenWallet Foundation Ws API
  slug: openwallet-foundation-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwallet-foundation/openapi/openwallet-foundation-ws-api-openapi.yml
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
  domain: openwallet.foundation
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
  dnssec: false
  dnssec_validated: false
  domain: aca-py.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 19:06:38 2027 GMT
  host: openwallet.foundation
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 03:11:49 2027 GMT
  host: aca-py.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 14:04:28 2027 GMT
  host: credo.js.org
  hsts: false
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
name: OpenWallet Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenWallet Foundation, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenWallet Foundation
provider_slug: openwallet-foundation
slug: openwallet-foundation-domain-security
source_filename: openwallet-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openwallet.foundation\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:06:38 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: aca-py.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 03:11:49 2027 GMT\n  hsts: false\n- host: credo.js.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:04:28 2027 GMT\n  hsts: false\ndomains:\n- domain: openwallet.foundation\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: aca-py.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openwallet-foundation/security/openwallet-foundation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Credentials
- Digital Wallet
- Identity
- Linux Foundation
---
