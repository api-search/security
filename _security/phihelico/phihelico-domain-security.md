---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: phihelico.com
  spf: true
hosts:
- cert_expires: Jan 22 01:11:54 2027 GMT
  host: phihelico.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PHI Aviation LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PHI Aviation LLC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: PHI Aviation LLC
provider_slug: phihelico
slug: phihelico-domain-security
source_filename: phihelico-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phihelico.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 01:11:54 2027 GMT\n  hsts: false\ndomains:\n- domain: phihelico.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phihelico/security/phihelico-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Aviation
- Helicopter
- Transportation
- Energy Services
- Air Medical
---
