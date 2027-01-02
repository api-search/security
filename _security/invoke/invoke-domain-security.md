---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: invoke.com
  spf: false
hosts:
- cert_expires: May 20 15:35:44 2027 GMT
  host: www.invoke.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Invoke Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Invoke, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Invoke
provider_slug: invoke
slug: invoke-domain-security
source_filename: invoke-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.invoke.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 15:35:44 2027 GMT\n  hsts: null\ndomains:\n- domain: invoke.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invoke/security/invoke-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Platform
- Integration
- Developers
---
