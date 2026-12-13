---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: trustonion.io
  spf: true
hosts:
- cert_expires: Jan  2 23:45:51 2027 GMT
  host: trustonion.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trust Onion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trust Onion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Trust Onion
provider_slug: trustonion-io
slug: trustonion-io-domain-security
source_filename: trustonion-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trustonion.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 23:45:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trustonion.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trustonion-io/security/trustonion-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity Verification
- AI Voice Clone Protection
- Fraud Prevention
- Family Security
- Financial Services
---
