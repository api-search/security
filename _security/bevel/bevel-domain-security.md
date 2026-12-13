---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: bevel.health
  spf: true
hosts:
- cert_expires: Jan 26 01:35:23 2027 GMT
  host: www.bevel.health
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bevel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bevel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bevel
provider_slug: bevel
slug: bevel-domain-security
source_filename: bevel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bevel.health\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 01:35:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bevel.health\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bevel/security/bevel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Health
- Wellness
- Wearables
- Health Data
- Fitness
- Artificial Intelligence
- Consumer Health
---
