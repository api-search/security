---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: centuryrealestate.in
  spf: true
hosts:
- cert_expires: Jan 22 21:01:35 2027 GMT
  host: centuryrealestate.in
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Century Real Estate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Century Real Estate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Century Real Estate
provider_slug: centuryrealestate
slug: centuryrealestate-domain-security
source_filename: centuryrealestate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: centuryrealestate.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 21:01:35 2027 GMT\n  hsts: false\ndomains:\n- domain: centuryrealestate.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/centuryrealestate/security/centuryrealestate-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- Builder
- Bangalore
- Residential
- Commercial
---
