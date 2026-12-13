---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: canopusai.com
  spf: true
hosts:
- cert_expires: Jan 11 02:49:16 2027 GMT
  host: www.canopusai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Canopus Networks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Canopus Networks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Canopus Networks
provider_slug: canopus-networks
slug: canopus-networks-domain-security
source_filename: canopus-networks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.canopusai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 02:49:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: canopusai.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canopus-networks/security/canopus-networks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Network Observability
- Artificial Intelligence
- Education
- Enterprise
- Security
---
