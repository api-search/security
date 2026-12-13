---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scienter.xyz
  spf: true
hosts:
- cert_expires: Jan  9 15:43:05 2027 GMT
  host: scienter.xyz
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scienter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scienter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scienter
provider_slug: scienter-xyz
slug: scienter-xyz-domain-security
source_filename: scienter-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scienter.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 15:43:05 2027 GMT\n  hsts: null\ndomains:\n- domain: scienter.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scienter-xyz/security/scienter-xyz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Crypto forensic
- On-chain Evidence
- Litigation Support
---
