---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rentercheck.co.uk
  spf: true
hosts:
- cert_expires: Feb  1 03:39:23 2027 GMT
  host: rentercheck.co.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RenterCheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RenterCheck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RenterCheck
provider_slug: rentercheck-co-uk
slug: rentercheck-co-uk-domain-security
source_filename: rentercheck-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rentercheck.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:39:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rentercheck.co.uk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rentercheck-co-uk/security/rentercheck-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Property
- Rent
- United Kingdom
- Tenancy
---
