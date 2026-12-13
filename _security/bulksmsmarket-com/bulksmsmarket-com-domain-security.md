---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: bulksmsmarket.com
  spf: true
hosts:
- cert_expires: Jan 31 13:48:41 2027 GMT
  host: www.bulksmsmarket.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bulk SMS Market Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bulk SMS Market, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bulk SMS Market
provider_slug: bulksmsmarket-com
slug: bulksmsmarket-com-domain-security
source_filename: bulksmsmarket-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bulksmsmarket.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:48:41 2027 GMT\n  hsts: false\ndomains:\n- domain: bulksmsmarket.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bulksmsmarket-com/security/bulksmsmarket-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SMS
- Marketplace
- B2B
- Communications
---
