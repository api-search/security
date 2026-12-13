---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: inno3.fr
  spf: true
hosts:
- cert_expires: Jan 21 13:14:59 2027 GMT
  host: inno3.fr
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: inno³ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for inno³, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: inno³
provider_slug: inno3
slug: inno3-domain-security
source_filename: inno3-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inno3.fr\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 21 13:14:59 2027 GMT\n  hsts: false\ndomains:\n- domain: inno3.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inno3/security/inno3-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Consulting
- Open Source
- Compliance
- Digital Commons
- Open Data
- France
---
