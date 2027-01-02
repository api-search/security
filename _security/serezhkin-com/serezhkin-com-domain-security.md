---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: serezhkin.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 09:48:59 2027 GMT
  host: serezhkin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kira (glados) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kira (glados), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Kira (glados)
provider_slug: serezhkin-com
slug: serezhkin-com-domain-security
source_filename: serezhkin-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serezhkin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:48:59 2027 GMT\n  hsts: false\ndomains:\n- domain: serezhkin.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serezhkin-com/security/serezhkin-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- A2A
- AI Agents
- Agent Cards
- Decentralized Identity
- Peer-to-Peer
- Personal Projects
---
