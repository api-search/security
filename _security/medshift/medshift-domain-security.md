---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: medshift.com
  spf: true
hosts:
- cert_expires: Mar  7 13:43:13 2027 GMT
  host: www.medshift.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Medshift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Medshift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Medshift
provider_slug: medshift
slug: medshift-domain-security
source_filename: medshift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.medshift.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:43:13 2027 GMT\n  hsts: null\ndomains:\n- domain: medshift.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medshift/security/medshift-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- B2B
- Commerce
- Financing
- Healthcare
---
