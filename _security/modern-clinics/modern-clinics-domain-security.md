---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: modernclinics.com
  spf: true
hosts:
- cert_expires: Jan 15 00:40:53 2027 GMT
  host: modernclinics.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Modern Clinics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Modern Clinics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Modern Clinics
provider_slug: modern-clinics
slug: modern-clinics-domain-security
source_filename: modern-clinics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: modernclinics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 00:40:53 2027 GMT\n  hsts: false\ndomains:\n- domain: modernclinics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modern-clinics/security/modern-clinics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Dental Services
- Aesthetic Clinic
- Cosmetic Dentistry
- Skin Rejuvenation
- Botox
- Laser Hair Removal
- Dental Implants
- Orthodontics
---
