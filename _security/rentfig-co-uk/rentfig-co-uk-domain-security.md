---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: rentfig.co.uk
  spf: true
hosts:
- cert_expires: Dec 17 06:18:19 2026 GMT
  host: rentfig.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RentFig Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RentFig, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: RentFig
provider_slug: rentfig-co-uk
slug: rentfig-co-uk-domain-security
source_filename: rentfig-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rentfig.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 17 06:18:19 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rentfig.co.uk\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rentfig-co-uk/security/rentfig-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Landlord Software
- Property Management
- United Kingdom
- Real Estate
---
