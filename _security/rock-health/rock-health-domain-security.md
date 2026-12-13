---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: rockhealth.com
  spf: true
hosts:
- cert_expires: Dec 30 19:27:15 2026 GMT
  host: rockhealth.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rock Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rock Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rock Health
provider_slug: rock-health
slug: rock-health-domain-security
source_filename: rock-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rockhealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 19:27:15 2026 GMT\n  hsts: false\ndomains:\n- domain: rockhealth.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rock-health/security/rock-health-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Venture Capital
- Digital Health
- Investment
- Startups
---
