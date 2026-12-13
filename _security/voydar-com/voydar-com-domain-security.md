---
api_specs:
- filename: voydar-com-openapi-generated.yml
  format: yaml
  label: Voydar API
  slug: voydar-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voydar-com/openapi/_ae-authored/voydar-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: voydar.com
  spf: true
hosts:
- cert_expires: Dec 30 15:11:24 2026 GMT
  host: voydar.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Voydar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voydar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Voydar
provider_slug: voydar-com
slug: voydar-com-domain-security
source_filename: voydar-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voydar.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 15:11:24 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: voydar.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voydar-com/security/voydar-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Maritime
- Data
- Tracking
- Open Data
---
