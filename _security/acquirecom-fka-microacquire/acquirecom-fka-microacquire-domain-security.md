---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: acquire.com
  spf: true
hosts:
- cert_expires: Mar  7 15:20:41 2027 GMT
  host: acquire.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Acquire.com (fka MicroAcquire) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acquire.com (fka MicroAcquire), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Acquire.com (fka MicroAcquire)
provider_slug: acquirecom-fka-microacquire
slug: acquirecom-fka-microacquire-domain-security
source_filename: acquirecom-fka-microacquire-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acquire.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 15:20:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: acquire.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acquirecom-fka-microacquire/security/acquirecom-fka-microacquire-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Mergers and Acquisitions
- Startups
- Business Brokerage
- Software-as-a-Service
- Deal Flow
---
