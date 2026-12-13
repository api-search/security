---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: zenvault.eu
  spf: true
hosts:
- cert_expires: Feb  6 15:50:58 2027 GMT
  host: zenvault.eu
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ZenVault Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZenVault, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ZenVault
provider_slug: zenvault-eu
slug: zenvault-eu-domain-security
source_filename: zenvault-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zenvault.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 15:50:58 2027 GMT\n  hsts: false\ndomains:\n- domain: zenvault.eu\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zenvault-eu/security/zenvault-eu-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Memory
- Webhook
- Scheduling
- Free
---
