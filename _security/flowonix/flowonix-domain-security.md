---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: flowonix.com
  spf: true
hosts:
- cert_expires: Dec 24 22:55:46 2026 GMT
  host: flowonix.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flowonix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flowonix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Flowonix
provider_slug: flowonix
slug: flowonix-domain-security
source_filename: flowonix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flowonix.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 24 22:55:46 2026 GMT\n  hsts: false\ndomains:\n- domain: flowonix.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flowonix/security/flowonix-domain-security.yml
summary_line: TLSv1.2
tags:
- Medical
- Drug Delivery
- Neurology
- Medical Devices
- FDA
---
