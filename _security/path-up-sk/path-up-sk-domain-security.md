---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dnssec: true
  domain: path-up.sk
  spf: true
hosts:
- cert_expires: Jan 20 07:43:53 2027 GMT
  host: path-up.sk
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Path-UP s.r.o. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Path-UP s.r.o., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Path-UP s.r.o.
provider_slug: path-up-sk
slug: path-up-sk-domain-security
source_filename: path-up-sk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: path-up.sk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 07:43:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: path-up.sk\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/path-up-sk/security/path-up-sk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web Development
- Slovakia
- Small Business
- Custom Websites
- Digital Services
---
