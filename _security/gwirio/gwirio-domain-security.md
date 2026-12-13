---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: gwirio.com
  spf: true
hosts:
- cert_expires: Jan  8 18:07:26 2027 GMT
  host: www.gwirio.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gwirio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gwirio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Gwirio
provider_slug: gwirio
slug: gwirio-domain-security
source_filename: gwirio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gwirio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 18:07:26 2027 GMT\n  hsts: false\ndomains:\n- domain: gwirio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gwirio/security/gwirio-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Trust
- Data Lifecycle
- Privacy
- Identity
- Fraud Risk
---
