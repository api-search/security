---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: bitlightlabs.com
  spf: true
hosts:
- cert_expires: Feb 23 08:28:10 2027 GMT
  host: bitlightlabs.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bitlight Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bitlight Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Bitlight Labs
provider_slug: bitlight-labs
slug: bitlight-labs-domain-security
source_filename: bitlight-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitlightlabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:28:10 2027 GMT\n  hsts: false\ndomains:\n- domain: bitlightlabs.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitlight-labs/security/bitlight-labs-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Bitcoin
- Lightning
- RGB
- Infrastructure
---
