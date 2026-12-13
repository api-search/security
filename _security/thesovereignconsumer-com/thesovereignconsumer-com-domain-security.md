---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thesovereignconsumer.com
  spf: true
hosts:
- cert_expires: Jan  6 08:02:10 2027 GMT
  host: thesovereignconsumer.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Sovereign Consumer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Sovereign Consumer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: The Sovereign Consumer
provider_slug: thesovereignconsumer-com
slug: thesovereignconsumer-com-domain-security
source_filename: thesovereignconsumer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thesovereignconsumer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 08:02:10 2027 GMT\n  hsts: false\ndomains:\n- domain: thesovereignconsumer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thesovereignconsumer-com/security/thesovereignconsumer-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Privacy
- Identity Wallet
- Bitcoin
---
