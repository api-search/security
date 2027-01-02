---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: chorussleep.com
  spf: true
hosts:
- cert_expires: Feb 15 02:47:32 2027 GMT
  host: www.chorussleep.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chorus Sleep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chorus Sleep, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Chorus Sleep
provider_slug: chorus-sleep
slug: chorus-sleep-domain-security
source_filename: chorus-sleep-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chorussleep.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 02:47:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: chorussleep.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chorus-sleep/security/chorus-sleep-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Sleep Therapy
- Digital Health
- Telehealth
- CBT-I
- Sleep Apnea
- Insomnia
- Home Sleep Test
- Clinician Services
---
