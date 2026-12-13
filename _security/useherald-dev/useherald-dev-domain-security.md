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
  domain: useherald.dev
  spf: true
hosts:
- cert_expires: Jan 12 23:24:10 2027 GMT
  host: useherald.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Herald Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Herald, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Herald
provider_slug: useherald-dev
slug: useherald-dev-domain-security
source_filename: useherald-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: useherald.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 23:24:10 2027 GMT\n  hsts: false\ndomains:\n- domain: useherald.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/useherald-dev/security/useherald-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Agents
- Analytics
- E-Commerce
- Monitoring
---
