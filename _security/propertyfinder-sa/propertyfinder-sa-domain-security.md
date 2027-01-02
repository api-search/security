---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: propertyfinder.com
  spf: true
hosts:
- cert_expires: Jun  7 12:10:27 2027 GMT
  host: propertyfinder.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Propertyfinder Sa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Propertyfinder Sa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Propertyfinder Sa
provider_slug: propertyfinder-sa
slug: propertyfinder-sa-domain-security
source_filename: propertyfinder-sa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: propertyfinder.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 12:10:27 2027 GMT\n  hsts: false\ndomains:\n- domain: propertyfinder.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propertyfinder-sa/security/propertyfinder-sa-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real Estate
- Technology
- MENAT
- Property Search
- Mortgage
- Agents
- New Projects
- Transaction
---
