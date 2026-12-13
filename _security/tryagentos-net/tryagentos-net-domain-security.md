---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tryagentos.net
  spf: true
hosts:
- cert_expires: Feb 24 22:22:03 2027 GMT
  host: tryagentos.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AgentOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentOS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AgentOS
provider_slug: tryagentos-net
slug: tryagentos-net-domain-security
source_filename: tryagentos-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryagentos.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 22:22:03 2027 GMT\n  hsts: false\ndomains:\n- domain: tryagentos.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryagentos-net/security/tryagentos-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Knowledge Base
- Integration
- Automation
---
