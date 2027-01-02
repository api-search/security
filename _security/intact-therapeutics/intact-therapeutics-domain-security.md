---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: intacttherapeutics.com
  spf: true
hosts:
- cert_expires: Mar  5 23:15:55 2027 GMT
  host: www.intacttherapeutics.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Intact Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intact Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Intact Therapeutics
provider_slug: intact-therapeutics
slug: intact-therapeutics-domain-security
source_filename: intact-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.intacttherapeutics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:15:55 2027 GMT\n  hsts: false\ndomains:\n- domain: intacttherapeutics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intact-therapeutics/security/intact-therapeutics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Biopharma
- Gastrointestinal
- Drug Delivery
- Clinical Stage
---
