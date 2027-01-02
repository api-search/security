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
  domain: moveguides.com
  spf: true
hosts:
- cert_expires: Jun 29 00:58:53 2027 GMT
  host: www.moveguides.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moveguides Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moveguides, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Moveguides
provider_slug: moveguides
slug: moveguides-domain-security
source_filename: moveguides-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.moveguides.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 29 00:58:53 2027 GMT\n  hsts: false\ndomains:\n- domain: moveguides.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moveguides/security/moveguides-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Relocation
- Workforce
- Human Resources
- Global Talent
- Software-as-a-Service
---
