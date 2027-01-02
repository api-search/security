---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: modumetal.com
  spf: true
hosts:
- cert_expires: Feb 20 07:56:45 2027 GMT
  host: www.modumetal.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Modumetal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Modumetal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Modumetal
provider_slug: modumetal
slug: modumetal-domain-security
source_filename: modumetal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.modumetal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 07:56:45 2027 GMT\n  hsts: false\ndomains:\n- domain: modumetal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modumetal/security/modumetal-domain-security.yml
summary_line: TLSv1.3
tags:
- Nanotechnology
- metal alloys
- Industrial Materials
- Sustainable Manufacturing
---
