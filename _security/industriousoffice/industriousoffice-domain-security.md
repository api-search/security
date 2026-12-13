---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: industriousoffice.com
  spf: true
hosts:
- cert_expires: May  6 12:56:54 2027 GMT
  host: www.industriousoffice.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Industrious Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Industrious, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Industrious
provider_slug: industriousoffice
slug: industriousoffice-domain-security
source_filename: industriousoffice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.industriousoffice.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 12:56:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: industriousoffice.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/industriousoffice/security/industriousoffice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Co-Working
- Office Space
- Real Estate
- Flexible Work
- Community
---
