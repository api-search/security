---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: fullcryo.com
  spf: true
hosts:
- cert_expires: May 13 02:04:36 2027 GMT
  host: fullcryo.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 中科富海科技股份有限公司 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 中科富海科技股份有限公司, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 中科富海科技股份有限公司
provider_slug: fullcryo
slug: fullcryo-domain-security
source_filename: fullcryo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fullcryo.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 13 02:04:36 2027 GMT\n  hsts: false\ndomains:\n- domain: fullcryo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fullcryo/security/fullcryo-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Low Temperature
- Industrial Gas
- Hydrogen
- Cryogenics
- Energy
---
