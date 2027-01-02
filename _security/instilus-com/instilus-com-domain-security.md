---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: instilus.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 15:29:15 2027 GMT
  host: instilus.com
  hsts: null
  https: true
  https_record:
    alias: true
    ech: false
    present: true
    priority: 0
    target: hdfc73ac.up.railway.app.
  tls_version: TLSv1.3
- cert_expires: Jan 26 03:30:02 2027 GMT
  host: www.instilus.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: instilus-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for instilus-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: instilus-com
provider_slug: instilus-com
slug: instilus-com-domain-security
source_filename: instilus-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: instilus.com\n  https_record:\n    present: true\n    priority: 0\n    target: hdfc73ac.up.railway.app.\n    ech: false\n    alias: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 15:29:15 2027 GMT\n  hsts: null\n- host: www.instilus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:30:02 2027 GMT\n  hsts: null\ndomains:\n- domain: instilus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instilus-com/security/instilus-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Valuation
- Shopify
- Tools
- Finance
---
