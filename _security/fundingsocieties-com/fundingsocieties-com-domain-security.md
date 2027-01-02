---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: fundingsocieties.com.my
  spf: true
hosts:
- cert_expires: Feb 19 23:58:08 2027 GMT
  host: fundingsocieties.com.my
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Funding Societies Malaysia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Funding Societies Malaysia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Funding Societies Malaysia
provider_slug: fundingsocieties-com
slug: fundingsocieties-com-domain-security
source_filename: fundingsocieties-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fundingsocieties.com.my\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:58:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fundingsocieties.com.my\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fundingsocieties-com/security/fundingsocieties-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Finance
- Small Business
- Investment
- Malaysia
---
