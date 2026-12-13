---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: bluumbio.com
  spf: true
hosts:
- cert_expires: Jan 14 14:50:52 2027 GMT
  host: www.bluumbio.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BLUUMBIO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BLUUMBIO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: BLUUMBIO
provider_slug: bluumbio
slug: bluumbio-domain-security
source_filename: bluumbio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bluumbio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 14:50:52 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: bluumbio.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bluumbio/security/bluumbio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Bioengineering
- Environmental
- Restoration
- Climate
---
