---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: datacanvas.com
  spf: false
hosts:
- cert_expires: Feb  9 20:14:52 2027 GMT
  host: datacanvas.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DataCanvas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataCanvas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: DataCanvas
provider_slug: datacanvas
slug: datacanvas-domain-security
source_filename: datacanvas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datacanvas.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:14:52 2027 GMT\n  hsts: false\ndomains:\n- domain: datacanvas.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datacanvas/security/datacanvas-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Cloud
- Infrastructure
- Machine Learning
---
