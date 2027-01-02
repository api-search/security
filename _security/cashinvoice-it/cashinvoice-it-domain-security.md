---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: cashinvoice.it
  spf: true
hosts:
- cert_expires: Jan 26 16:26:27 2027 GMT
  host: cashinvoice.it
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cashinvoice It Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cashinvoice It, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Cashinvoice It
provider_slug: cashinvoice-it
slug: cashinvoice-it-domain-security
source_filename: cashinvoice-it-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cashinvoice.it\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:26:27 2027 GMT\n  hsts: false\ndomains:\n- domain: cashinvoice.it\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cashinvoice-it/security/cashinvoice-it-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
