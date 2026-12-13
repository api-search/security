---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: getflitch.com
  spf: true
hosts:
- cert_expires: Feb  5 22:42:37 2027 GMT
  host: www.getflitch.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flitch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flitch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Flitch
provider_slug: flitch
slug: flitch-domain-security
source_filename: flitch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getflitch.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 22:42:37 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: getflitch.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flitch/security/flitch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Point-of-Sale
- Lumberyard
- Inventory
- Software-as-a-Service
---
