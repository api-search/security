---
api_specs:
- filename: ipwhois-net-api-openapi.json
  format: json
  label: IPWhois.net API API
  slug: ipwhois-net-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipwhois-net/openapi/_original/ipwhois-net-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: ipwhois.net
  spf: true
hosts:
- cert_expires: Feb 11 01:59:05 2027 GMT
  host: ipwhois.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IPWhois.net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IPWhois.net, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IPWhois.net
provider_slug: ipwhois-net
slug: ipwhois-net-domain-security
source_filename: ipwhois-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ipwhois.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:59:05 2027 GMT\n  hsts: false\ndomains:\n- domain: ipwhois.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ipwhois-net/security/ipwhois-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- IP
- Geolocation
- ASN
- threat
---
