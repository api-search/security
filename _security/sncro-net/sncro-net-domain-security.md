---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sncro.net
  spf: true
hosts:
- cert_expires: Mar 23 23:34:30 2027 GMT
  host: sncro.net
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: sncro-net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sncro-net, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: sncro-net
provider_slug: sncro-net
slug: sncro-net-domain-security
source_filename: sncro-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sncro.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:34:30 2027 GMT\n  hsts: null\ndomains:\n- domain: sncro.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sncro-net/security/sncro-net-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
