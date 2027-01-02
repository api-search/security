---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: augmentinc.co
  spf: true
hosts:
- cert_expires: Jan 16 18:31:22 2027 GMT
  host: augmentinc.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Augment Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Augment Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Augment Inc.
provider_slug: augment-inc
slug: augment-inc-domain-security
source_filename: augment-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: augmentinc.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 18:31:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: augmentinc.co\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/augment-inc/security/augment-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Startups
- Y Combinator
- Stealth
- Exam Preparation
- Education
- Artificial Intelligence
---
