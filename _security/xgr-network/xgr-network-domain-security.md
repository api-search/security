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
  domain: xgr.network
  spf: true
hosts:
- cert_expires: Feb  6 17:08:48 2027 GMT
  host: xgr.network
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XGR.Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XGR.Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: XGR.Network
provider_slug: xgr-network
slug: xgr-network-domain-security
source_filename: xgr-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xgr.network\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:08:48 2027 GMT\n  hsts: false\ndomains:\n- domain: xgr.network\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xgr-network/security/xgr-network-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Blockchain
- Infrastructure
- Interchain
- Tokenization
- Artificial Intelligence
---
