---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: neophore.com
  spf: true
hosts:
- cert_expires: Feb 24 15:03:31 2027 GMT
  host: www.neophore.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Neophore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neophore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Neophore
provider_slug: neophore
slug: neophore-domain-security
source_filename: neophore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neophore.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 15:03:31 2027 GMT\n  hsts: false\ndomains:\n- domain: neophore.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neophore/security/neophore-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Biotechnology
- Immunotherapy
- Cancer
- DNA Repair
- Healthcare
---
