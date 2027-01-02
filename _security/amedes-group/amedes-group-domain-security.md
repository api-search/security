---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: amedes-group.com
  spf: true
hosts:
- cert_expires: Jan 19 01:11:37 2027 GMT
  host: amedes-group.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Amedes Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amedes Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Amedes Group
provider_slug: amedes-group
slug: amedes-group-domain-security
source_filename: amedes-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: amedes-group.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 19 01:11:37 2027 GMT\n  hsts: false\ndomains:\n- domain: amedes-group.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amedes-group/security/amedes-group-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Healthcare
- Medical Diagnostics
- Laboratory Medicine
- Human Genetics
- Pathology
- Germany
---
