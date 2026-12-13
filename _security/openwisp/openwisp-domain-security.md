---
api_specs:
- filename: openwisp-openapi-generated.yml
  format: yaml
  label: OpenWISP API
  slug: openwisp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwisp/openapi/_ae-authored/openwisp-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: openwisp.org
  spf: false
hosts:
- cert_expires: Jan  6 13:53:09 2027 GMT
  host: openwisp.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenWISP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenWISP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: OpenWISP
provider_slug: openwisp
slug: openwisp-domain-security
source_filename: openwisp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openwisp.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 13:53:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openwisp.org\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openwisp/security/openwisp-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Network Management
- Open Source
- OpenWrt
- RADIUS
- Wi-Fi
- IoT
- Self-Hosted
---
