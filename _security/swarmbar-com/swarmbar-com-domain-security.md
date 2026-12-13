---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: swarmbar.com
  spf: false
hosts:
- cert_expires: Dec 31 19:48:47 2026 GMT
  host: swarmbar.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Swarm Bar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swarm Bar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Swarm Bar
provider_slug: swarmbar-com
slug: swarmbar-com-domain-security
source_filename: swarmbar-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swarmbar.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 19:48:47 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swarmbar.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swarmbar-com/security/swarmbar-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
