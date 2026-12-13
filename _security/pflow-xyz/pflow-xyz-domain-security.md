---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pflow.xyz
  spf: false
hosts:
- cert_expires: Jan 12 11:49:47 2027 GMT
  host: pflow.xyz
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pflow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: pflow
provider_slug: pflow-xyz
slug: pflow-xyz-domain-security
source_filename: pflow-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pflow.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 11:49:47 2027 GMT\n  hsts: false\ndomains:\n- domain: pflow.xyz\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pflow-xyz/security/pflow-xyz-domain-security.yml
summary_line: TLSv1.3
tags:
- Petri nets
- Ontology
---
