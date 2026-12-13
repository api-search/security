---
description: ''
domains:
- caa:
  - 0 iodef "mailto:DIRECTION@takawen.dz"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tkawen.com
  spf: true
hosts:
- cert_expires: Feb 12 04:31:51 2027 GMT
  host: tkawen.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TKAWEN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TKAWEN, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TKAWEN
provider_slug: tkawen-com
slug: tkawen-com-domain-security
source_filename: tkawen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tkawen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:31:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tkawen.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:DIRECTION@takawen.dz\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tkawen-com/security/tkawen-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Digital
- Startups
- Algeria
- Artificial Intelligence
---
