---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: walletmcppass.com
  spf: true
hosts:
- cert_expires: Feb  8 02:09:12 2027 GMT
  host: walletmcppass.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: walletmcppass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for walletmcppass, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: walletmcppass
provider_slug: walletmcppass-com
slug: walletmcppass-com-domain-security
source_filename: walletmcppass-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: walletmcppass.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 02:09:12 2027 GMT\n  hsts: null\ndomains:\n- domain: walletmcppass.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/walletmcppass-com/security/walletmcppass-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Apple Wallet
- Artificial Intelligence
- Pass Generation
- Privacy
---
