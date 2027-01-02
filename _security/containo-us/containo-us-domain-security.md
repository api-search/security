---
api_specs:
- filename: containo-us-openapi-generated.yml
  format: yaml
  label: containo API
  slug: containo-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/containo-us/openapi/_ae-authored/containo-us-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: containo.us
  spf: true
hosts:
- cert_expires: Mar  8 04:05:01 2027 GMT
  host: containo.us
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: containo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for containo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: containo
provider_slug: containo-us
slug: containo-us-domain-security
source_filename: containo-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: containo.us\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:05:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: containo.us\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/containo-us/security/containo-us-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Gateway
- API Management
- Kubernetes Ingress
- AI Gateway
- MCP Gateway
- Cloud‑Native Proxy
---
