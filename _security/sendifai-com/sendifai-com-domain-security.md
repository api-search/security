---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sendifai.com
  spf: true
hosts:
- cert_expires: Feb 21 16:00:02 2027 GMT
  host: sendifai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: sendifai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sendifai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: sendifai
provider_slug: sendifai-com
slug: sendifai-com-domain-security
source_filename: sendifai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendifai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:00:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sendifai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendifai-com/security/sendifai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Email Marketing
- Artificial Intelligence
- Non-Profit
- Church
---
