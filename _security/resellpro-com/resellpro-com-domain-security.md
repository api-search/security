---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: resellpro.com
  spf: true
hosts:
- cert_expires: Jan 25 16:32:02 2027 GMT
  host: resellpro.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Resell Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resell Pro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Resell Pro
provider_slug: resellpro-com
slug: resellpro-com-domain-security
source_filename: resellpro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: resellpro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:32:02 2027 GMT\n  hsts: false\ndomains:\n- domain: resellpro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resellpro-com/security/resellpro-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Market Intelligence
- Vinted
- Reseller Tools
---
