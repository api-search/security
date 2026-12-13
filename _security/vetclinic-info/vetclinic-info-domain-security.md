---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: vetclinic.info
  spf: true
hosts:
- cert_expires: Jan 11 22:15:47 2027 GMT
  host: vetclinic.info
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VetClinic.info Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VetClinic.info, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: VetClinic.info
provider_slug: vetclinic-info
slug: vetclinic-info-domain-security
source_filename: vetclinic-info-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vetclinic.info\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 22:15:47 2027 GMT\n  hsts: false\ndomains:\n- domain: vetclinic.info\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vetclinic-info/security/vetclinic-info-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Veterinary
- Directory
- Healthcare
- Pets
- US
---
