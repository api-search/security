---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: usebridgecore.com
  spf: false
hosts:
- cert_expires: Jan 13 21:32:38 2027 GMT
  host: usebridgecore.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bridgecore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bridgecore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Bridgecore
provider_slug: usebridgecore-com
slug: usebridgecore-com-domain-security
source_filename: usebridgecore-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usebridgecore.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 21:32:38 2027 GMT\n  hsts: false\ndomains:\n- domain: usebridgecore.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usebridgecore-com/security/usebridgecore-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Integration
- Automation
- Software-as-a-Service
- Workflows
---
