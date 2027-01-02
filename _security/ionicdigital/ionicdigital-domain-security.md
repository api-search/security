---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: ionicdigital.com
  spf: true
hosts:
- cert_expires: Jan 16 19:03:40 2027 GMT
  host: ionicdigital.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ionic Digital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ionic Digital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ionic Digital
provider_slug: ionicdigital
slug: ionicdigital-domain-security
source_filename: ionicdigital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ionicdigital.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 19:03:40 2027 GMT\n  hsts: false\ndomains:\n- domain: ionicdigital.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ionicdigital/security/ionicdigital-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- HPC
- Infrastructure
- Data Center
---
