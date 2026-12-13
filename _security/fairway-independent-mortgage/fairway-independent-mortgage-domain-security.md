---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: fairway.com
  spf: true
hosts:
- cert_expires: Jan 28 15:16:35 2027 GMT
  host: www.fairway.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fairway Independent Mortgage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fairway Independent Mortgage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fairway Independent Mortgage
provider_slug: fairway-independent-mortgage
slug: fairway-independent-mortgage-domain-security
source_filename: fairway-independent-mortgage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fairway.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:16:35 2027 GMT\n  hsts: false\ndomains:\n- domain: fairway.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fairway-independent-mortgage/security/fairway-independent-mortgage-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Mortgage
- Lending
- Home Loans
- Financial Services
- USA
---
