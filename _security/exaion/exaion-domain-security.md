---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: exaion.com
  spf: true
hosts:
- cert_expires: Dec 31 22:24:16 2026 GMT
  host: exaion.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Exaion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exaion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Exaion
provider_slug: exaion
slug: exaion-domain-security
source_filename: exaion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exaion.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 22:24:16 2026 GMT\n  hsts: false\ndomains:\n- domain: exaion.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exaion/security/exaion-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Private Cloud
- HPC
- Artificial Intelligence
- Blockchain
- Node as a Service
- Cloud Infrastructure
---
