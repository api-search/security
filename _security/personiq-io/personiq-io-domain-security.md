---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: personiq.io
  spf: true
hosts:
- cert_expires: Dec 22 02:13:45 2026 GMT
  host: personiq.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PersonIQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PersonIQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PersonIQ
provider_slug: personiq-io
slug: personiq-io-domain-security
source_filename: personiq-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: personiq.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 22 02:13:45 2026 GMT\n  hsts: false\ndomains:\n- domain: personiq.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/personiq-io/security/personiq-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Identity
- Search
- Data
- Privacy
---
