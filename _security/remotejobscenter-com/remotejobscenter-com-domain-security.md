---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: remotejobscenter.com
  spf: false
hosts:
- cert_expires: Dec 29 00:36:37 2026 GMT
  host: remotejobscenter.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Remote Jobs Center Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Remote Jobs Center, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Remote Jobs Center
provider_slug: remotejobscenter-com
slug: remotejobscenter-com-domain-security
source_filename: remotejobscenter-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: remotejobscenter.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 00:36:37 2026 GMT\n  hsts: false\ndomains:\n- domain: remotejobscenter.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remotejobscenter-com/security/remotejobscenter-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Remote Work
- Job Board
- Marketplace
- Careers
- Company
---
