---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: movellus.com
  spf: true
hosts:
- cert_expires: Feb 27 14:56:32 2027 GMT
  host: www.movellus.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Movellus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Movellus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Movellus
provider_slug: movelluscircuitsincorporated
slug: movelluscircuitsincorporated-domain-security
source_filename: movelluscircuitsincorporated-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.movellus.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 14:56:32 2027 GMT\n  hsts: false\ndomains:\n- domain: movellus.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/movelluscircuitsincorporated/security/movelluscircuitsincorporated-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- DigitalIP
- Semiconductors
- SOC
- Chip Design
---
