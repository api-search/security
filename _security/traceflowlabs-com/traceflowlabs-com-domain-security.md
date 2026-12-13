---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: traceflowlabs.com
  spf: true
hosts:
- cert_expires: Dec 29 15:18:02 2026 GMT
  host: traceflowlabs.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TraceFlow Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TraceFlow Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TraceFlow Labs
provider_slug: traceflowlabs-com
slug: traceflowlabs-com-domain-security
source_filename: traceflowlabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traceflowlabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 15:18:02 2026 GMT\n  hsts: false\ndomains:\n- domain: traceflowlabs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traceflowlabs-com/security/traceflowlabs-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Software
- Offline-First
- Traceability
- Food Safety
- Africa
---
