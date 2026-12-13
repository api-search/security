---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: videohistoryproject.org
  spf: true
hosts:
- cert_expires: Feb 16 08:49:22 2027 GMT
  host: videohistoryproject.org
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Video History Project Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Video History Project, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Video History Project
provider_slug: videohistoryproject-org
slug: videohistoryproject-org-domain-security
source_filename: videohistoryproject-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: videohistoryproject.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:49:22 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: videohistoryproject.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/videohistoryproject-org/security/videohistoryproject-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Video
- History
- Art
- Non-Profit
- Research
---
