---
api_specs:
- filename: asyncapi.yml
  format: yaml
  label: gRPC Health Checking Service
  slug: grpc-health-checking
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/grpc/asyncapi.yml
- filename: asyncapi.yml
  format: yaml
  label: gRPC Server Reflection
  slug: grpc-server-reflection
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/grpc/asyncapi.yml
- filename: grpc-channelz-api-openapi.yml
  format: yaml
  label: gRPC Channelz API
  slug: grpc-channelz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grpc/openapi/grpc-channelz-api-openapi.yml
- filename: grpc-health-checking-api-openapi.yml
  format: yaml
  label: gRPC Health Checking API
  slug: grpc-health-checking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grpc/openapi/grpc-health-checking-api-openapi.yml
- filename: grpc-reflection-api-openapi.yml
  format: yaml
  label: gRPC Reflection API
  slug: grpc-reflection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grpc/openapi/grpc-reflection-api-openapi.yml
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
  domain: grpc.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: protobuf.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 14:07:11 2027 GMT
  host: grpc.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 18 04:54:23 2027 GMT
  host: protobuf.dev
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: gRPC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for gRPC, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: gRPC
provider_slug: grpc
slug: grpc-domain-security
source_filename: grpc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grpc.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 14:07:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: protobuf.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 04:54:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: grpc.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: protobuf.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\
  \ []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grpc/security/grpc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CNCF
- HTTP/2
- Microservices
- Protocol Buffers
- RPC
---
