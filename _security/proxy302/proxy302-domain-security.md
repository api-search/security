---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: proxy302.com
  spf: true
hosts:
- cert_expires: Feb  4 14:19:02 2027 GMT
  host: proxy302.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Proxy302 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proxy302, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Proxy302
provider_slug: proxy302
slug: proxy302-domain-security
source_filename: proxy302-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxy302.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:19:02 2027 GMT\n  hsts: false\ndomains:\n- domain: proxy302.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxy302/security/proxy302-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Proxy
- Residential
- ISP
- Data Center
---
