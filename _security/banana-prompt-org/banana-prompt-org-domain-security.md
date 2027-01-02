---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: banana-prompt.org
  spf: true
hosts:
- cert_expires: Feb 25 06:17:25 2027 GMT
  host: banana-prompt.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nano Banana Prompts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nano Banana Prompts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nano Banana Prompts
provider_slug: banana-prompt-org
slug: banana-prompt-org-domain-security
source_filename: banana-prompt-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: banana-prompt.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:17:25 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: banana-prompt.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banana-prompt-org/security/banana-prompt-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Prompts
- AI Art
- Credit
---
