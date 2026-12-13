---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: yieldcave.com
  spf: true
hosts:
- cert_expires: Jan 14 02:39:14 2027 GMT
  host: yieldcave.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: YieldCave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YieldCave, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: YieldCave
provider_slug: yieldcave-com
slug: yieldcave-com-domain-security
source_filename: yieldcave-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yieldcave.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 02:39:14 2027 GMT\n  hsts: false\ndomains:\n- domain: yieldcave.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yieldcave-com/security/yieldcave-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Finance
- Tokenization
- Data
- Artificial Intelligence
- Open Source
---
