---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: causalens.com
  spf: true
hosts:
- cert_expires: Feb  4 08:00:06 2027 GMT
  host: causalens.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- host: dara.causalens.com
  https: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: causaLens Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for causaLens, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: causaLens
provider_slug: causalens
slug: causalens-domain-security
source_filename: causalens-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: causalens.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 08:00:06 2027 GMT\n  hsts: null\n- host: dara.causalens.com\n  https: false\ndomains:\n- domain: causalens.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/causalens/security/causalens-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Causal AI
- Machine Learning
- Data Science
- Decision Intelligence
- Analytics
- Agents
- Open Source
- Python
- Self-Hosted
- Digital Workers
---
