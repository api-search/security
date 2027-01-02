---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: makor-group.com
  spf: true
hosts:
- cert_expires: Mar 15 01:50:56 2027 GMT
  host: makor-group.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Makor Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Makor Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Makor Group
provider_slug: makor-group
slug: makor-group-domain-security
source_filename: makor-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: makor-group.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 01:50:56 2027 GMT\n  hsts: false\ndomains:\n- domain: makor-group.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/makor-group/security/makor-group-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Finance
- Execution
- Institutional
- Advisory
---
