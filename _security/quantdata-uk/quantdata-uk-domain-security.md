---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quantdata.uk
  spf: false
hosts:
- cert_expires: Feb 18 19:00:14 2027 GMT
  host: quantdata.uk
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quant Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quant Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Quant Data
provider_slug: quantdata-uk
slug: quantdata-uk-domain-security
source_filename: quantdata-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantdata.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 19:00:14 2027 GMT\n  hsts: false\ndomains:\n- domain: quantdata.uk\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quantdata-uk/security/quantdata-uk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Data
- Analytics
- Research
- Artificial Intelligence
---
