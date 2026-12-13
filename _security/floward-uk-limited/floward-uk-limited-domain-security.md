---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: floward.com
  spf: true
hosts:
- cert_expires: Feb 28 06:27:03 2027 GMT
  host: floward.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Floward UK Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Floward UK Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Floward UK Limited
provider_slug: floward-uk-limited
slug: floward-uk-limited-domain-security
source_filename: floward-uk-limited-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: floward.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 06:27:03 2027 GMT\n  hsts: null\ndomains:\n- domain: floward.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/floward-uk-limited/security/floward-uk-limited-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Flowers
- Gifts
- E-Commerce
- Delivery
---
