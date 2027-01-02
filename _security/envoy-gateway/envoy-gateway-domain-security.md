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
  domain: envoyproxy.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 02:35:47 2027 GMT
  host: gateway.envoyproxy.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Envoy Gateway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Envoy Gateway, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Envoy Gateway
provider_slug: envoy-gateway
slug: envoy-gateway-domain-security
source_filename: envoy-gateway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gateway.envoyproxy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 02:35:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: envoyproxy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/envoy-gateway/security/envoy-gateway-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- API Gateway
- CNCF
- Envoy
- Kubernetes
- Open Source
- Gateway API
- Ingress
- Service Mesh
- Cloud-Native
- gRPC
---
