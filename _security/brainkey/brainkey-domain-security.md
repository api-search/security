---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: brainkey.ai
  spf: true
hosts:
- cert_expires: Feb  7 11:42:48 2027 GMT
  host: www.brainkey.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BrainKey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BrainKey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BrainKey
provider_slug: brainkey
slug: brainkey-domain-security
source_filename: brainkey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brainkey.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:42:48 2027 GMT\n  hsts: false\ndomains:\n- domain: brainkey.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brainkey/security/brainkey-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
