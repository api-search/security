---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: alga.bio
  spf: true
hosts:
- cert_expires: Feb 10 04:47:51 2027 GMT
  host: www.alga.bio
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alga Biosciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alga Biosciences, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Alga Biosciences
provider_slug: alga-biosciences
slug: alga-biosciences-domain-security
source_filename: alga-biosciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alga.bio\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:47:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: alga.bio\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alga-biosciences/security/alga-biosciences-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Agriculture
- Climate
- Methane Reduction
- Livestock
- Algae
- Animal Feed
- Y Combinator
---
