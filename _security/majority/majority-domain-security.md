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
  domain: majority.com
  spf: true
hosts:
- cert_expires: Feb 21 08:28:39 2027 GMT
  host: majority.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MAJORITY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MAJORITY, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MAJORITY
provider_slug: majority
slug: majority-domain-security
source_filename: majority-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: majority.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:28:39 2027 GMT\n  hsts: false\ndomains:\n- domain: majority.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/majority/security/majority-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Banking
- Debit Cards
- Credit Cards
- Money Transfer
- International Calling
- Mobile Top‑ups
- Membership
---
