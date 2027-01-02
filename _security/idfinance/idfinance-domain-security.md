---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: idfinance.com
  spf: true
hosts:
- cert_expires: Feb 12 17:24:20 2027 GMT
  host: idfinance.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Idfinance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Idfinance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Idfinance
provider_slug: idfinance
slug: idfinance-domain-security
source_filename: idfinance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: idfinance.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:24:20 2027 GMT\n  hsts: false\ndomains:\n- domain: idfinance.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/idfinance/security/idfinance-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fintech
- Personal Finance
- Credit Building
- Inclusive Banking
- Spain
---
