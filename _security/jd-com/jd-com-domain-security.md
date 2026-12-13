---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: jd.com
  spf: true
hosts:
- host: jd.com
  https: false
- cert_expires: Jun 10 08:16:16 2027 GMT
  host: open.jd.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
- cert_expires: Dec 20 04:28:34 2026 GMT
  host: api.jd.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: JD.com (Jingdong) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JD.com (Jingdong), probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: JD.com (Jingdong)
provider_slug: jd-com
slug: jd-com-domain-security
source_filename: jd-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jd.com\n  https: false\n- host: open.jd.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 08:16:16 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.jd.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 20 04:28:34 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jd.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jd-com/security/jd-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Marketplace
- China
- Cloud Platform
- Logistics
- Retail
- JD Open Platform
- JD Cloud
- JOS
---
