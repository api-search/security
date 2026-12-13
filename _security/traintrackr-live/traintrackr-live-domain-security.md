---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: traintrackr.live
  spf: true
hosts:
- cert_expires: Jan 11 20:27:17 2027 GMT
  host: traintrackr.live
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Traintrackr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traintrackr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Traintrackr
provider_slug: traintrackr-live
slug: traintrackr-live-domain-security
source_filename: traintrackr-live-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traintrackr.live\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 20:27:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: traintrackr.live\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traintrackr-live/security/traintrackr-live-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Transportation
- Live Data
- United Kingdom
- Train Times
---
