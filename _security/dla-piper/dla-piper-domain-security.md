---
description: ''
domains:
- caa:
  - 0 issuemail "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: dlapiper.com
  spf: true
hosts:
- cert_expires: Dec 27 21:23:14 2026 GMT
  host: dlapiper.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DLA Piper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DLA Piper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DLA Piper
provider_slug: dla-piper
slug: dla-piper-domain-security
source_filename: dla-piper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dlapiper.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 21:23:14 2026 GMT\n  hsts: null\ndomains:\n- domain: dlapiper.com\n  dnssec: false\n  caa:\n  - 0 issuemail \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dla-piper/security/dla-piper-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Legal
- Law Firms
- Professional Services
- Artificial Intelligence
- Regulatory Compliance
---
