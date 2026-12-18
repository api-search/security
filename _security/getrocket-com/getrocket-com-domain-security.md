---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: getrocket.com
  spf: true
hosts:
- cert_expires: May 20 12:53:01 2027 GMT
  host: www.getrocket.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rocket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rocket, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rocket
provider_slug: getrocket-com
slug: getrocket-com-domain-security
source_filename: getrocket-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getrocket.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 12:53:01 2027 GMT\n  hsts: false\ndomains:\n- domain: getrocket.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getrocket-com/security/getrocket-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Recruiting
- Hiring
- Talent Acquisition
- Startups
- Staffing
- Human Resources
---
