---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: pinata.cloud
  spf: true
hosts:
- cert_expires: Mar  1 21:21:30 2027 GMT
  host: pinata.cloud
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pinata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinata, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pinata
provider_slug: go-pinata
slug: go-pinata-domain-security
source_filename: go-pinata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinata.cloud\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 21:21:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pinata.cloud\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/go-pinata/security/go-pinata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IPFS
- Decentralized Storage
- File Uploads
- Developer Tools
- Private IPFS
---
