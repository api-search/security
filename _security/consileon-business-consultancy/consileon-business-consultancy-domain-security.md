---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: consileon.de
  spf: true
hosts:
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: www.consileon.de
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Consileon Business Consultancy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Consileon Business Consultancy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Consileon Business Consultancy
provider_slug: consileon-business-consultancy
slug: consileon-business-consultancy-domain-security
source_filename: consileon-business-consultancy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.consileon.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: consileon.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/consileon-business-consultancy/security/consileon-business-consultancy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Consulting
- Management
- IT
- Digital Transformation
- Germany
---
