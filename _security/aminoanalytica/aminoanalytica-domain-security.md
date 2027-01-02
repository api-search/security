---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: aminoanalytica.com
  spf: true
hosts:
- cert_expires: Feb 18 21:14:35 2027 GMT
  host: www.aminoanalytica.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AminoAnalytica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AminoAnalytica, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AminoAnalytica
provider_slug: aminoanalytica
slug: aminoanalytica-domain-security
source_filename: aminoanalytica-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aminoanalytica.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 21:14:35 2027 GMT\n  hsts: false\ndomains:\n- domain: aminoanalytica.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aminoanalytica/security/aminoanalytica-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Biodefense
- Diagnostics
- Biotechnology
- Artificial Intelligence
- Pandemic Preparedness
---
