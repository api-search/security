---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hbtn.com
  spf: true
hosts:
- cert_expires: Jan 31 16:27:23 2027 GMT
  host: hbtn.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Holberton Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Holberton, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Holberton
provider_slug: holberton
slug: holberton-domain-security
source_filename: holberton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hbtn.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:27:23 2027 GMT\n  hsts: false\ndomains:\n- domain: hbtn.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/holberton/security/holberton-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Education
- Software Engineering
- Artificial Intelligence
- Training
---
