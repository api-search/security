---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: brightwave.io
  spf: true
hosts:
- cert_expires: Mar  1 19:53:38 2027 GMT
  host: brightwave.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Brightwave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brightwave, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Brightwave
provider_slug: brightwave-io
slug: brightwave-io-domain-security
source_filename: brightwave-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brightwave.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:53:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: brightwave.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brightwave-io/security/brightwave-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Compliance
- Infrastructure
- Agents
---
