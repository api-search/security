---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: newomics.com
  spf: true
hosts:
- cert_expires: Jan 26 13:06:04 2027 GMT
  host: www.newomics.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Newomics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Newomics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Newomics
provider_slug: newomics
slug: newomics-domain-security
source_filename: newomics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.newomics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 13:06:04 2027 GMT\n  hsts: null\ndomains:\n- domain: newomics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/newomics/security/newomics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Mass Spectrometry
- Multiomics
- Clinical Diagnostics
- Biomarker Discovery
- Drug Development
- Food Monitoring
- Environmental Monitoring
- Forensic Analysis
---
