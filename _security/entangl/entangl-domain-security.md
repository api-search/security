---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: entangl.com
  spf: false
hosts:
- cert_expires: Feb  2 12:06:59 2027 GMT
  host: www.entangl.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Entangl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Entangl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Entangl
provider_slug: entangl
slug: entangl-domain-security
source_filename: entangl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.entangl.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:06:59 2027 GMT\n  hsts: false\ndomains:\n- domain: entangl.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/entangl/security/entangl-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Data Centers
- Critical Infrastructure
- Operational Technology
- Industrial Monitoring
- Artificial Intelligence
- Y Combinator
---
