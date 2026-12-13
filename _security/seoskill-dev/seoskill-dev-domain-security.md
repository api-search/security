---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: seoskill.dev
  spf: true
hosts:
- cert_expires: Feb  7 15:43:18 2027 GMT
  host: seoskill.dev
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SEO Skill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEO Skill, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SEO Skill
provider_slug: seoskill-dev
slug: seoskill-dev-domain-security
source_filename: seoskill-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seoskill.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 15:43:18 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: seoskill.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seoskill-dev/security/seoskill-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- Automation
- Artificial Intelligence
- Marketing
- Software-as-a-Service
---
