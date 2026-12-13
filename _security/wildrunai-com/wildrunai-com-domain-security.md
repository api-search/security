---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: wildrunai.com
  spf: true
hosts:
- cert_expires: Feb 13 05:24:23 2027 GMT
  host: wildrunai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WildRun AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WildRun AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: WildRun AI
provider_slug: wildrunai-com
slug: wildrunai-com-domain-security
source_filename: wildrunai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wildrunai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:24:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wildrunai.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wildrunai-com/security/wildrunai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- SEO
- Local Business
- Marketing Automation
- Oregon
---
