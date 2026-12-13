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
  domain: angstrom-ai.com
  spf: true
hosts:
- cert_expires: Feb 20 13:59:47 2027 GMT
  host: www.angstrom-ai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ångström AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ångström AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ångström AI
provider_slug: angstrom-ai
slug: angstrom-ai-domain-security
source_filename: angstrom-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.angstrom-ai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 13:59:47 2027 GMT\n  hsts: false\ndomains:\n- domain: angstrom-ai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/angstrom-ai/security/angstrom-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Drug Discovery
- Pharmaceuticals
- Computational Chemistry
- Molecular Simulation
- Machine Learning
---
