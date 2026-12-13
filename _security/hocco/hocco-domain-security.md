---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: true
  domain: hocco.com
  spf: true
hosts:
- cert_expires: Jan  9 23:12:02 2027 GMT
  host: www.hocco.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hocco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hocco, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Hocco
provider_slug: hocco
slug: hocco-domain-security
source_filename: hocco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hocco.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  9 23:12:02 2027 GMT\n  hsts: false\ndomains:\n- domain: hocco.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hocco/security/hocco-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Company
- Music
- Studio
- Backline
- Rentals
- France
---
