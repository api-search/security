---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: quantadt.com
  spf: true
hosts:
- cert_expires: Feb 20 09:07:07 2027 GMT
  host: quantadt.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quanta Dialysis Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quanta Dialysis Technologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Quanta Dialysis Technologies
provider_slug: quanta-dialysis-technologies
slug: quanta-dialysis-technologies-domain-security
source_filename: quanta-dialysis-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantadt.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 09:07:07 2027 GMT\n  hsts: false\ndomains:\n- domain: quantadt.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quanta-dialysis-technologies/security/quanta-dialysis-technologies-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Medical Devices
- Hemodialysis
- Healthcare
- Kidney Care
---
