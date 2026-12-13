---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: repofuse.com
  spf: false
hosts:
- cert_expires: Feb 13 04:55:09 2027 GMT
  host: repofuse.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RepoFuse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RepoFuse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: RepoFuse
provider_slug: repofuse-com
slug: repofuse-com-domain-security
source_filename: repofuse-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: repofuse.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:55:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: repofuse.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/repofuse-com/security/repofuse-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Software-as-a-Service
- Code Analysis
- Product Discovery
- Automation
- Privacy
---
