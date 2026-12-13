---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: quelvio.com
  spf: true
hosts:
- cert_expires: Jan  2 16:24:29 2027 GMT
  host: quelvio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quelvio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quelvio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Quelvio
provider_slug: quelvio-com
slug: quelvio-com-domain-security
source_filename: quelvio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quelvio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 16:24:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quelvio.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quelvio-com/security/quelvio-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Memory
- Knowledge
- Agents
---
