---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: lightning.network
  spf: true
hosts:
- cert_expires: Mar  2 16:00:38 2027 GMT
  host: lightning.network
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lightning Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightning Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lightning Network
provider_slug: lightningnetwork
slug: lightningnetwork-domain-security
source_filename: lightningnetwork-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lightning.network\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:00:38 2027 GMT\n  hsts: false\ndomains:\n- domain: lightning.network\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightningnetwork/security/lightningnetwork-domain-security.yml
summary_line: TLSv1.3
tags:
- Bitcoin
- Payments
- Blockchain
- Open Source
- Decentralized
---
