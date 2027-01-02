---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: connectrpc.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 20:01:59 2027 GMT
  host: connectrpc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Connect-RPC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Connect-RPC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Connect-RPC
provider_slug: connect-rpc
slug: connect-rpc-domain-security
source_filename: connect-rpc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: connectrpc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 20:01:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: connectrpc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/connect-rpc/security/connect-rpc-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Apache 2.0
- Buf
- Code Generation
- Connect Protocol
- gRPC
- gRPC-Web
- HTTP
- Open Source
- Protocol Buffers
- RPC
- SDK
---
