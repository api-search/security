---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: ipsecure.com
  spf: true
hosts:
- cert_expires: Feb  4 09:16:07 2027 GMT
  host: www.ipsecure.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IPSecure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IPSecure, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IPSecure
provider_slug: ipsecure
slug: ipsecure-domain-security
source_filename: ipsecure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ipsecure.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:16:07 2027 GMT\n  hsts: false\ndomains:\n- domain: ipsecure.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ipsecure/security/ipsecure-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Brand Protection
- E-Commerce
- Marketplace
- Anti Counterfeit
- Security
---
