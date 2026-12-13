---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hamistergroup.com
  spf: true
hosts:
- cert_expires: Feb 25 04:46:44 2027 GMT
  host: hamistergroup.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hamister Group, LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hamister Group, LLC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hamister Group, LLC
provider_slug: hamistergroup
slug: hamistergroup-domain-security
source_filename: hamistergroup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hamistergroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:46:44 2027 GMT\n  hsts: false\ndomains:\n- domain: hamistergroup.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hamistergroup/security/hamistergroup-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real Estate
- Hospitality
- Investment
- Senior Living
---
