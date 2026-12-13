---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: ctext.org
  spf: true
hosts:
- cert_expires: Feb 23 17:39:45 2027 GMT
  host: ctext.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chinese Text Project Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chinese Text Project, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Chinese Text Project
provider_slug: chinese-text-project
slug: chinese-text-project-domain-security
source_filename: chinese-text-project-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ctext.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:39:45 2027 GMT\n  hsts: false\ndomains:\n- domain: ctext.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chinese-text-project/security/chinese-text-project-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Dictionaries
- Public APIs
---
