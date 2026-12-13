---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hawaiianbros.com
  spf: true
hosts:
- cert_expires: Feb  3 11:18:58 2027 GMT
  host: www.hawaiianbros.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hawaiian Bros Island Grill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hawaiian Bros Island Grill, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hawaiian Bros Island Grill
provider_slug: hawaiian-bros-island-grill
slug: hawaiian-bros-island-grill-domain-security
source_filename: hawaiian-bros-island-grill-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hawaiianbros.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:18:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hawaiianbros.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hawaiian-bros-island-grill/security/hawaiian-bros-island-grill-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Catering
- Rewards
- Franchising
---
