---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: selina.com
  spf: true
hosts:
- cert_expires: Feb 21 15:34:52 2027 GMT
  host: selina.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Selina Com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Selina Com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Selina Com
provider_slug: selina-com
slug: selina-com-domain-security
source_filename: selina-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: selina.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:34:52 2027 GMT\n  hsts: false\ndomains:\n- domain: selina.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/selina-com/security/selina-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
