---
api_specs:
- filename: netmaker-client-installation-openapi-generated.yml
  format: yaml
  label: Netmaker client installation API
  slug: client-installation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netmaker/openapi/_ae-authored/netmaker-client-installation-openapi-generated.yml
- filename: netmaker-core-openapi-generated.yml
  format: yaml
  label: Netmaker core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netmaker/openapi/_ae-authored/netmaker-core-openapi-generated.yml
- filename: netmaker-how-to-guides-openapi-generated.yml
  format: yaml
  label: Netmaker How To Guides API
  slug: how-to-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netmaker/openapi/_ae-authored/netmaker-how-to-guides-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: netmaker.io
  spf: true
hosts:
- cert_expires: Feb 11 16:44:01 2027 GMT
  host: www.netmaker.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Netmaker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netmaker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Netmaker
provider_slug: netmaker
slug: netmaker-domain-security
source_filename: netmaker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.netmaker.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:44:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: netmaker.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netmaker/security/netmaker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Networking
- Zero Trust
- VPN
- Wire Guard
- Cloud
---
