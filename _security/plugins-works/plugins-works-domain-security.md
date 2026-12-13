---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: plugins.works
  spf: true
hosts:
- cert_expires: Jan 11 10:43:45 2027 GMT
  host: plugins.works
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plugins Works Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plugins Works, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Plugins Works
provider_slug: plugins-works
slug: plugins-works-domain-security
source_filename: plugins-works-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plugins.works\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 10:43:45 2027 GMT\n  hsts: false\ndomains:\n- domain: plugins.works\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plugins-works/security/plugins-works-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Plugins
- ChatGPT
- Small Apps
---
