---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: x402shield.dev
  spf: true
hosts:
- cert_expires: Feb  2 11:54:43 2027 GMT
  host: x402shield.dev
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: x402shield-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for x402shield-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: x402shield-dev
provider_slug: x402shield-dev
slug: x402shield-dev-domain-security
source_filename: x402shield-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x402shield.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:54:43 2027 GMT\n  hsts: null\ndomains:\n- domain: x402shield.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/x402shield-dev/security/x402shield-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
