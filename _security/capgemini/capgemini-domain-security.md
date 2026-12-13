---
description: ''
domains:
- caa:
  - 0 issuewild "sectigo.com"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "certigna.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: capgemini.com
  spf: true
hosts:
- cert_expires: Feb 17 02:22:08 2027 GMT
  host: www.capgemini.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Capgemini Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capgemini, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Capgemini
provider_slug: capgemini
slug: capgemini-domain-security
source_filename: capgemini-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.capgemini.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 02:22:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: capgemini.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"certigna.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capgemini/security/capgemini-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Consulting
- IT Services
- Digital Transformation
- Cloud
- Artificial Intelligence
- Engineering
---
