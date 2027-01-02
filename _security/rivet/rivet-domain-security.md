---
api_specs:
- filename: rivet-actors-api-openapi.yml
  format: yaml
  label: Rivet Actors API
  slug: rivet-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivet/openapi/rivet-actors-api-openapi.yml
- filename: rivet-gateway-api-openapi.yml
  format: yaml
  label: Rivet Gateway API
  slug: rivet-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivet/openapi/rivet-gateway-api-openapi.yml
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
  domain: rivet.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 01:40:48 2027 GMT
  host: www.rivet.dev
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
- cert_expires: Jan 27 23:09:24 2027 GMT
  host: api.rivet.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rivet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rivet, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Rivet
provider_slug: rivet
slug: rivet-domain-security
source_filename: rivet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rivet.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 01:40:48 2027 GMT\n  hsts: false\n- host: api.rivet.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:09:24 2027 GMT\n  hsts: false\ndomains:\n- domain: rivet.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rivet/security/rivet-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Infrastructure
- Actors
- Stateful Compute
- AI Agents
- Real-Time
- Serverless
- Edge
- WebSocket
- Durable Execution
- Developer Tools
---
