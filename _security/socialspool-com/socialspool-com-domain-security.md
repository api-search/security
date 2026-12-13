---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: socialspool.com
  spf: true
hosts:
- cert_expires: Dec 28 10:59:33 2026 GMT
  host: socialspool.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SocialSpool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SocialSpool, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SocialSpool
provider_slug: socialspool-com
slug: socialspool-com-domain-security
source_filename: socialspool-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialspool.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 10:59:33 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: socialspool.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialspool-com/security/socialspool-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Scheduling
- Social Media
- Automation
- Software-as-a-Service
- Marketing
---
