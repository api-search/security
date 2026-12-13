---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: elemenohealth.com
  spf: true
hosts:
- cert_expires: Feb  5 12:32:43 2027 GMT
  host: www.elemenohealth.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elemeno Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elemeno Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Elemeno Health
provider_slug: elemeno-health
slug: elemeno-health-domain-security
source_filename: elemeno-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elemenohealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 12:32:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: elemenohealth.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elemeno-health/security/elemeno-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health Systems
- Rural Health
- Pharma
- Clinical Trials
- Operational Enablement
- Training
---
