---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: netbasesolutions.com
  spf: true
hosts:
- cert_expires: Feb 19 08:19:58 2027 GMT
  host: netbasesolutions.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Netbasesolutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netbasesolutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Netbasesolutions
provider_slug: netbasesolutions
slug: netbasesolutions-domain-security
source_filename: netbasesolutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netbasesolutions.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:19:58 2027 GMT\n  hsts: false\ndomains:\n- domain: netbasesolutions.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netbasesolutions/security/netbasesolutions-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Managed IT Services
- Microsoft 365
- Tech Solutions
- Professional Services
---
