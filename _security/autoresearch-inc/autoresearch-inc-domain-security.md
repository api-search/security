---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: autoresearch.inc
  spf: true
hosts:
- cert_expires: Jan 13 00:39:14 2027 GMT
  host: autoresearch.inc
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Autoresearch, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autoresearch, Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Autoresearch, Inc.
provider_slug: autoresearch-inc
slug: autoresearch-inc-domain-security
source_filename: autoresearch-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autoresearch.inc\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 00:39:14 2027 GMT\n  hsts: false\ndomains:\n- domain: autoresearch.inc\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autoresearch-inc/security/autoresearch-inc-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Formal Verification
- Theorem Proving
- AI Agents
- Software Security
- Lean
---
