---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: onesupport.com
  spf: true
hosts:
- cert_expires: Jan 27 23:19:03 2027 GMT
  host: www.onesupport.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OneSupport Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OneSupport, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OneSupport
provider_slug: onesupport
slug: onesupport-domain-security
source_filename: onesupport-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.onesupport.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:19:03 2027 GMT\n  hsts: null\ndomains:\n- domain: onesupport.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onesupport/security/onesupport-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Customer Experience
- Cloud
- Contact Center
- Managed IT
---
