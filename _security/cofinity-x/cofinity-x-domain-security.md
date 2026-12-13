---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: cofinity-x.com
  spf: true
hosts:
- cert_expires: Jan 25 22:16:10 2027 GMT
  host: www.cofinity-x.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cofinity-X Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cofinity-X, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cofinity-X
provider_slug: cofinity-x
slug: cofinity-x-domain-security
source_filename: cofinity-x-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cofinity-x.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 22:16:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cofinity-x.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cofinity-x/security/cofinity-x-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Ecosystem
- Industrial
- Catena-X
- Software-as-a-Service
---
