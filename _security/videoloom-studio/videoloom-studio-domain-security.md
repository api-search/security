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
  domain: videoloom.studio
  spf: true
hosts:
- cert_expires: Dec 29 06:18:55 2026 GMT
  host: videoloom.studio
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: videoloom-studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for videoloom-studio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: videoloom-studio
provider_slug: videoloom-studio
slug: videoloom-studio-domain-security
source_filename: videoloom-studio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: videoloom.studio\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 06:18:55 2026 GMT\n  hsts: null\ndomains:\n- domain: videoloom.studio\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/videoloom-studio/security/videoloom-studio-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
