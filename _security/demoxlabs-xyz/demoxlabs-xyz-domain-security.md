---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: demoxlabs.xyz
  spf: true
hosts:
- cert_expires: Mar  2 10:20:11 2027 GMT
  host: www.demoxlabs.xyz
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Demox Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Demox Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Demox Labs
provider_slug: demoxlabs-xyz
slug: demoxlabs-xyz-domain-security
source_filename: demoxlabs-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.demoxlabs.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:20:11 2027 GMT\n  hsts: null\ndomains:\n- domain: demoxlabs.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/demoxlabs-xyz/security/demoxlabs-xyz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Blockchain
- Zero-Knowledge Proofs
- Crypto Wallets
- Aleo
- Privacy
- Web3
---
