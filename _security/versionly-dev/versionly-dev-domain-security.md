---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: versionly.dev
  spf: true
hosts:
- cert_expires: Feb 19 02:24:22 2027 GMT
  host: versionly.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WoWSQL Technologies Private Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WoWSQL Technologies Private Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WoWSQL Technologies Private Limited
provider_slug: versionly-dev
slug: versionly-dev-domain-security
source_filename: versionly-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: versionly.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:24:22 2027 GMT\n  hsts: false\ndomains:\n- domain: versionly.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/versionly-dev/security/versionly-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automation
- Developer Tools
- Monitoring
- Self Maintaining
---
