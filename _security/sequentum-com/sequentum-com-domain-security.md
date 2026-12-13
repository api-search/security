---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sequentum.com
  spf: true
hosts:
- cert_expires: Jan  2 01:42:39 2027 GMT
  host: sequentum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: sequentum-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sequentum-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: sequentum-com
provider_slug: sequentum-com
slug: sequentum-com-domain-security
source_filename: sequentum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sequentum.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 01:42:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sequentum.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sequentum-com/security/sequentum-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
