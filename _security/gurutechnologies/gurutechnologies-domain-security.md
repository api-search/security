---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: gurutechnologies.net
  spf: true
hosts:
- cert_expires: Jan  9 01:02:53 2027 GMT
  host: www.gurutechnologies.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gurutechnologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gurutechnologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gurutechnologies
provider_slug: gurutechnologies
slug: gurutechnologies-domain-security
source_filename: gurutechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gurutechnologies.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 01:02:53 2027 GMT\n  hsts: false\ndomains:\n- domain: gurutechnologies.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gurutechnologies/security/gurutechnologies-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Software Development
- Cloud Services
- DevOps
- Custom Applications
---
