---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: flairlabs.ai
  spf: true
hosts:
- cert_expires: Jan 28 04:18:41 2027 GMT
  host: www.flairlabs.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flair Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flair Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Flair Labs
provider_slug: flair-labs
slug: flair-labs-domain-security
source_filename: flair-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flairlabs.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:18:41 2027 GMT\n  hsts: false\ndomains:\n- domain: flairlabs.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flair-labs/security/flair-labs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Voice AI
- Mortgage
- Automation
- CRM
- Fintech
---
