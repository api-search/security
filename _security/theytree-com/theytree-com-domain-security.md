---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: theytree.com
  spf: false
hosts:
- cert_expires: Jan  9 12:59:59 2027 GMT
  host: theytree.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TheYtree Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheYtree, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TheYtree
provider_slug: theytree-com
slug: theytree-com-domain-security
source_filename: theytree-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theytree.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 12:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: theytree.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theytree-com/security/theytree-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Genealogy
- Genetics
- DNA
- Ancestry
- Open Data
---
