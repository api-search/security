---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: segron.com
  spf: true
hosts:
- cert_expires: Jan 27 10:14:30 2027 GMT
  host: segron.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SEGRON Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEGRON, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SEGRON
provider_slug: segron
slug: segron-domain-security
source_filename: segron-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: segron.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:14:30 2027 GMT\n  hsts: false\ndomains:\n- domain: segron.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/segron/security/segron-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Telecommunications
- QoE
- Testing
- Networks
- Software-as-a-Service
---
