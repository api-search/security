---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: propwalk.io
  spf: true
hosts:
- cert_expires: Jan 28 20:18:27 2027 GMT
  host: propwalk.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PropWalk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PropWalk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PropWalk
provider_slug: propwalk-io
slug: propwalk-io-domain-security
source_filename: propwalk-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: propwalk.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:18:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: propwalk.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propwalk-io/security/propwalk-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Social Media
- Artificial Intelligence
- Marketing
- Software-as-a-Service
---
