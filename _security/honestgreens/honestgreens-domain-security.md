---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: honestgreens.com
  spf: true
hosts:
- cert_expires: Apr 26 02:26:38 2027 GMT
  host: www.honestgreens.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Honestgreens Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Honestgreens, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Honestgreens
provider_slug: honestgreens
slug: honestgreens-domain-security
source_filename: honestgreens-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.honestgreens.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 02:26:38 2027 GMT\n  hsts: false\ndomains:\n- domain: honestgreens.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/honestgreens/security/honestgreens-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Restaurant
- Catering
- Real Food
- Spain
---
