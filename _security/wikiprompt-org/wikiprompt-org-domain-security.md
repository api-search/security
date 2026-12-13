---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wikiprompt.org
  spf: true
hosts:
- cert_expires: Feb 21 07:05:10 2027 GMT
  host: wikiprompt.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wikiprompt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wikiprompt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wikiprompt
provider_slug: wikiprompt-org
slug: wikiprompt-org-domain-security
source_filename: wikiprompt-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wikiprompt.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:05:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wikiprompt.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wikiprompt-org/security/wikiprompt-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Prompts
- Prompt encyclopedia
- AI Tools
- Open Dataset
---
