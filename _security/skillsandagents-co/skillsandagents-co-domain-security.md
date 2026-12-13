---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: skillsandagents.co
  spf: true
hosts:
- cert_expires: Jan  5 03:51:40 2027 GMT
  host: skillsandagents.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: skillsandagents-co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for skillsandagents-co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: skillsandagents-co
provider_slug: skillsandagents-co
slug: skillsandagents-co-domain-security
source_filename: skillsandagents-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skillsandagents.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 03:51:40 2027 GMT\n  hsts: false\ndomains:\n- domain: skillsandagents.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillsandagents-co/security/skillsandagents-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
