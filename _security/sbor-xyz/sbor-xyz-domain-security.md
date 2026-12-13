---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: sbor.xyz
  spf: true
hosts:
- cert_expires: Feb 20 22:01:04 2027 GMT
  host: sbor.xyz
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SBOR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SBOR, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SBOR
provider_slug: sbor-xyz
slug: sbor-xyz-domain-security
source_filename: sbor-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sbor.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 22:01:04 2027 GMT\n  hsts: false\ndomains:\n- domain: sbor.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sbor-xyz/security/sbor-xyz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Cryptocurrency
- Rate
- DeFi
---
