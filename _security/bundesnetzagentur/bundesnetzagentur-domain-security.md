---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "d-trust.de"
  - 0 issue "d-trust.net"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: bundesnetzagentur.de
  spf: true
hosts:
- cert_expires: Feb 25 19:45:02 2027 GMT
  host: www.bundesnetzagentur.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bundesnetzagentur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bundesnetzagentur, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bundesnetzagentur
provider_slug: bundesnetzagentur
slug: bundesnetzagentur-domain-security
source_filename: bundesnetzagentur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bundesnetzagentur.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:45:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bundesnetzagentur.de\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"d-trust.de\"\n  - 0 issue \"d-trust.net\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bundesnetzagentur/security/bundesnetzagentur-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
