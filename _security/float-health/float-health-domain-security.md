---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: floathealth.com
  spf: false
hosts:
- cert_expires: May 19 03:43:25 2027 GMT
  host: floathealth.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Float Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Float Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Float Health
provider_slug: float-health
slug: float-health-domain-security
source_filename: float-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: floathealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 03:43:25 2027 GMT\n  hsts: false\ndomains:\n- domain: floathealth.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/float-health/security/float-health-domain-security.yml
summary_line: TLSv1.3
tags:
- Health
- Digital Health
- Remote Monitoring
- Wearables
- Patient Care
---
