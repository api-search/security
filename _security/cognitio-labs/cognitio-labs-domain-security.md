---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: cognitioiq.com
  spf: true
hosts:
- cert_expires: Jan 31 22:13:56 2027 GMT
  host: cognitioiq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cognitio Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cognitio Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cognitio Labs
provider_slug: cognitio-labs
slug: cognitio-labs-domain-security
source_filename: cognitio-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cognitioiq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 22:13:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cognitioiq.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cognitio-labs/security/cognitio-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Food Tech
- Quality
- Compliance
---
