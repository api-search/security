---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: firmus.co
  spf: true
hosts:
- cert_expires: Feb  5 20:42:56 2027 GMT
  host: firmus.co
  hsts: true
  hsts_max_age: 604800
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Firmus Co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Firmus Co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Firmus Co
provider_slug: firmus-co
slug: firmus-co-domain-security
source_filename: firmus-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: firmus.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:42:56 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: firmus.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/firmus-co/security/firmus-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Cloud
- Infrastructure
- Efficiency
---
