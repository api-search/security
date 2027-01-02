---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: tritoncontainer.com
  spf: true
hosts:
- cert_expires: Feb 13 03:21:53 2027 GMT
  host: tritoncontainer.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tritoncontainer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tritoncontainer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tritoncontainer
provider_slug: tritoncontainer
slug: tritoncontainer-domain-security
source_filename: tritoncontainer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tritoncontainer.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 13 03:21:53 2027 GMT\n  hsts: false\ndomains:\n- domain: tritoncontainer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tritoncontainer/security/tritoncontainer-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Container Leasing
- Container Sales
- Intermodal Equipment
- Global Trade
- Shipping
- Logistics
- Construction
- Pharmaceuticals
---
