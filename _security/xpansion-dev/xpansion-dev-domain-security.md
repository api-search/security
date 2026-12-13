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
  domain: xpansion.dev
  spf: true
hosts:
- cert_expires: Dec 31 05:53:50 2026 GMT
  host: xpansion.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xpansion Framework Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xpansion Framework, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Xpansion Framework
provider_slug: xpansion-dev
slug: xpansion-dev-domain-security
source_filename: xpansion-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xpansion.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 05:53:50 2026 GMT\n  hsts: false\ndomains:\n- domain: xpansion.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xpansion-dev/security/xpansion-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Development Platform
- Memory Layer
- Quality Gates
- Tool Routing
---
