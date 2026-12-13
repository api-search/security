---
api_specs:
- filename: harmonic-openapi-generated.yml
  format: yaml
  label: Harmonic API
  slug: harmonic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harmonic/openapi/_ae-authored/harmonic-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: harmonic.fun
  spf: true
hosts:
- cert_expires: Jan 21 21:00:03 2027 GMT
  host: www.harmonic.fun
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 13 17:41:12 2027 GMT
  host: aristotle.harmonic.fun
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 18:15:06 2027 GMT
  host: docs.harmonic.fun
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Harmonic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harmonic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Harmonic
provider_slug: harmonic
slug: harmonic-domain-security
source_filename: harmonic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.harmonic.fun\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 21:00:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: aristotle.harmonic.fun\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:41:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.harmonic.fun\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 18:15:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: harmonic.fun\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harmonic/security/harmonic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Mathematics
- Formal Verification
- Theorem Proving
- Lean
- Machine Reasoning
- Developer Tools
---
