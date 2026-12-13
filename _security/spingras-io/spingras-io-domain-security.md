---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: spingras.io
  spf: true
hosts:
- cert_expires: Jan 29 13:56:06 2027 GMT
  host: spingras.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SpinGras Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpinGras, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SpinGras
provider_slug: spingras-io
slug: spingras-io-domain-security
source_filename: spingras-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spingras.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:56:06 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: spingras.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spingras-io/security/spingras-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Training
- Consulting
- Amsterdam
- EU AI Act
---
