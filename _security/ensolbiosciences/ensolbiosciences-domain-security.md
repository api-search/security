---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: ensolbio.co.kr
  spf: true
hosts:
- cert_expires: Feb 11 20:50:05 2027 GMT
  host: www.ensolbio.co.kr
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ensolbiosciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ensolbiosciences, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ensolbiosciences
provider_slug: ensolbiosciences
slug: ensolbiosciences-domain-security
source_filename: ensolbiosciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ensolbio.co.kr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:50:05 2027 GMT\n  hsts: false\ndomains:\n- domain: ensolbio.co.kr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ensolbiosciences/security/ensolbiosciences-domain-security.yml
summary_line: TLSv1.3
tags:
- Biotechnology
- Drug Discovery
- Peptide Synthesis
- Bioinformatics
- Clinical Trials
---
