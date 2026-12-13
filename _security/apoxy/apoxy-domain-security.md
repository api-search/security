---
api_specs:
- filename: apoxy-reference-openapi-generated.yml
  format: yaml
  label: Apoxy Platform API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apoxy/openapi/_ae-authored/apoxy-reference-openapi-generated.yml
- filename: apoxy-clrk-openapi-generated.yml
  format: yaml
  label: Apoxy CLRK API
  slug: clrk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apoxy/openapi/_ae-authored/apoxy-clrk-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: apoxy.dev
  spf: true
hosts:
- cert_expires: Mar  7 03:03:38 2027 GMT
  host: apoxy.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apoxy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apoxy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apoxy
provider_slug: apoxy
slug: apoxy-domain-security
source_filename: apoxy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apoxy.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 03:03:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apoxy.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apoxy/security/apoxy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- API Gateway
- Edge Computing
- Envoy
- Kubernetes
- Networking
- Tunneling
- MCP
- Observability
---
