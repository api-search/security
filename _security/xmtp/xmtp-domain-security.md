---
api_specs:
- filename: proto
  format: yaml
  label: XMTP Network gRPC API
  slug: xmtp-network-grpc-api
  spec_type: OpenAPI
  url: https://github.com/xmtp/proto
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: xmtp.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xmtp.network
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 12 20:03:57 2027 GMT
  host: www.xmtp.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 18:51:29 2027 GMT
  host: docs.xmtp.org
  hsts: false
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
- host: grpc.xmtp.network
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: XMTP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XMTP, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: XMTP
provider_slug: xmtp
slug: xmtp-domain-security
source_filename: xmtp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xmtp.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 20:03:57 2027 GMT\n  hsts: false\n- host: docs.xmtp.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:51:29 2027 GMT\n  hsts: false\n- host: grpc.xmtp.network\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: xmtp.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: xmtp.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n\
  \  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xmtp/security/xmtp-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Web3
- Messaging
- Encryption
- Decentralized
- Ethereum
- MLS
- Wallets
- Agents
---
