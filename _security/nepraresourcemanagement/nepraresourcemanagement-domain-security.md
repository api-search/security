---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: letsrecycle.in
  spf: true
hosts:
- cert_expires: Jan 16 06:51:02 2027 GMT
  host: www.letsrecycle.in
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NEPRA Resource Management Private Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NEPRA Resource Management Private Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NEPRA Resource Management Private Limited
provider_slug: nepraresourcemanagement
slug: nepraresourcemanagement-domain-security
source_filename: nepraresourcemanagement-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.letsrecycle.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 06:51:02 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: letsrecycle.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nepraresourcemanagement/security/nepraresourcemanagement-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Waste Management
- Sustainability
- Recycling
- India
---
