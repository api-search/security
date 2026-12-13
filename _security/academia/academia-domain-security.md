---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: academia.edu
  spf: true
hosts:
- cert_expires: Jan 24 06:42:18 2027 GMT
  host: www.academia.edu
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Academia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Academia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Academia
provider_slug: academia
slug: academia-domain-security
source_filename: academia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.academia.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 06:42:18 2027 GMT\n  hsts: null\ndomains:\n- domain: academia.edu\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/academia/security/academia-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Academic Research
- Research Papers
- Scholarly Publishing
- Higher Education
- Open Access
- Academic Social Network
- Preprints
- Research Discovery
---
