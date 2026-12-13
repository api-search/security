---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: velven.ai
  spf: false
hosts:
- cert_expires: Feb  4 10:41:38 2027 GMT
  host: velven.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Velven AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Velven AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Velven AI
provider_slug: velven-ai
slug: velven-ai-domain-security
source_filename: velven-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: velven.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:41:38 2027 GMT\n  hsts: null\ndomains:\n- domain: velven.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/velven-ai/security/velven-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
