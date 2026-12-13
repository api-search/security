---
api_specs:
- filename: tryvalor-ai-openapi-generated.yml
  format: yaml
  label: ValorAI API
  slug: tryvalor-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryvalor-ai/openapi/_ae-authored/tryvalor-ai-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: tryvalor.ai
  spf: true
hosts:
- cert_expires: Jan 27 20:06:19 2027 GMT
  host: tryvalor.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ValorAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ValorAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ValorAI
provider_slug: tryvalor-ai
slug: tryvalor-ai-domain-security
source_filename: tryvalor-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryvalor.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 20:06:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tryvalor.ai\n  dnssec: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryvalor-ai/security/tryvalor-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Veterans
- VA Claims
- Artificial Intelligence
- Subscription
---
