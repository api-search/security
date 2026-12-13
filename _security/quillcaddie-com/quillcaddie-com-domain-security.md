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
  domain: quillcaddie.com
  spf: true
hosts:
- cert_expires: Feb 14 21:16:57 2027 GMT
  host: quillcaddie.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QuillCaddie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuillCaddie, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: QuillCaddie
provider_slug: quillcaddie-com
slug: quillcaddie-com-domain-security
source_filename: quillcaddie-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quillcaddie.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:16:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quillcaddie.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quillcaddie-com/security/quillcaddie-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Workspace
- Capture
- Builder
- Developers
---
