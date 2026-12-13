---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: glassdome.com
  spf: true
hosts:
- cert_expires: Jan 26 12:30:24 2027 GMT
  host: glassdome.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Glassdome Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glassdome, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Glassdome
provider_slug: glassdome
slug: glassdome-domain-security
source_filename: glassdome-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glassdome.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:30:24 2027 GMT\n  hsts: null\ndomains:\n- domain: glassdome.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glassdome/security/glassdome-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Smart Factory
- Carbon Management
- Production Monitoring
- OEE
- Manufacturing SaaS
- Regulatory Compliance
---
