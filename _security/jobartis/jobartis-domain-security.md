---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: jobartis.com
  spf: true
hosts:
- cert_expires: Jan 29 04:33:52 2027 GMT
  host: www.jobartis.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jobartis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jobartis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jobartis
provider_slug: jobartis
slug: jobartis-domain-security
source_filename: jobartis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jobartis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 04:33:52 2027 GMT\n  hsts: false\ndomains:\n- domain: jobartis.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jobartis/security/jobartis-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Job Marketplace
- Angola
- Employment
- Recruiting
- Online Platform
- Jobartis
---
