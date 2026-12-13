---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xrpdomains.xyz
  spf: true
hosts:
- cert_expires: Jan 23 14:22:02 2027 GMT
  host: xrpdomains.xyz
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XRP Domains Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XRP Domains, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: XRP Domains
provider_slug: xrpdomains-xyz
slug: xrpdomains-xyz-domain-security
source_filename: xrpdomains-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xrpdomains.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 14:22:02 2027 GMT\n  hsts: false\ndomains:\n- domain: xrpdomains.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xrpdomains-xyz/security/xrpdomains-xyz-domain-security.yml
summary_line: TLSv1.3
tags:
- Identity
- Blockchain
- XRP
- Decentralized
- Web3
---
