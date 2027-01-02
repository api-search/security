---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: cognitionip.com
  spf: true
hosts:
- cert_expires: Mar  8 17:44:55 2027 GMT
  host: www.cognitionip.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cognition IP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cognition IP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cognition IP
provider_slug: cognition-ip
slug: cognition-ip-domain-security
source_filename: cognition-ip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cognitionip.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:44:55 2027 GMT\n  hsts: false\ndomains:\n- domain: cognitionip.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cognition-ip/security/cognition-ip-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Intellectual Property
- Patent-Management
- Enterprise Software
---
