---
api_specs:
- filename: snaphost-ai-openapi-generated.yml
  format: yaml
  label: SnapHost API
  slug: snaphost-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaphost-ai/openapi/_ae-authored/snaphost-ai-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: snaphost.ai
  spf: true
hosts:
- cert_expires: Feb  1 17:39:15 2027 GMT
  host: snaphost.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SnapHost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SnapHost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SnapHost
provider_slug: snaphost-ai
slug: snaphost-ai-domain-security
source_filename: snaphost-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snaphost.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 17:39:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: snaphost.ai\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snaphost-ai/security/snaphost-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Private Link
- Sharing
- Software-as-a-Service
- No Auth
---
