---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: reconstruct.dev
  spf: false
hosts:
- cert_expires: Jan  3 18:08:55 2027 GMT
  host: reconstruct.dev
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: reconstruct-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for reconstruct-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: reconstruct-dev
provider_slug: reconstruct-dev
slug: reconstruct-dev-domain-security
source_filename: reconstruct-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reconstruct.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 18:08:55 2027 GMT\n  hsts: null\ndomains:\n- domain: reconstruct.dev\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reconstruct-dev/security/reconstruct-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
---
