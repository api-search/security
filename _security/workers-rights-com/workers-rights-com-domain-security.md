---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: workers-rights.com
  spf: true
hosts:
- cert_expires: Feb  1 19:05:42 2027 GMT
  host: workers-rights.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Workers' Rights Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workers'' Rights, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Workers' Rights
provider_slug: workers-rights-com
slug: workers-rights-com-domain-security
source_filename: workers-rights-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workers-rights.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:05:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: workers-rights.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workers-rights-com/security/workers-rights-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Employment
- Legal Tech
- Workers
- Privacy
- Open Source
---
