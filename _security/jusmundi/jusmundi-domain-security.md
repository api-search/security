---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: jusmundi.com
  spf: true
hosts:
- cert_expires: Feb 22 07:29:52 2027 GMT
  host: jusmundi.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jusmundi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jusmundi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jusmundi
provider_slug: jusmundi
slug: jusmundi-domain-security
source_filename: jusmundi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jusmundi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 07:29:52 2027 GMT\n  hsts: null\ndomains:\n- domain: jusmundi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jusmundi/security/jusmundi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Legal Tech
- Data Analytics
- Artificial Intelligence
- Research
---
