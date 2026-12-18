---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: curbsidesos.com
  spf: true
hosts:
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: curbsidesos.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Curbside SOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Curbside SOS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Curbside SOS
provider_slug: curbsidesos-com
slug: curbsidesos-com-domain-security
source_filename: curbsidesos-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: curbsidesos.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: curbsidesos.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/curbsidesos-com/security/curbsidesos-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Roadside Assistance
- Towing
- Dispatch
- Automotive
- Transportation
- Public Safety
- Mobility
---
