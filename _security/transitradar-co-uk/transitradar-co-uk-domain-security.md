---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: transitradar.co.uk
  spf: true
hosts:
- cert_expires: Feb 21 00:40:43 2027 GMT
  host: transitradar.co.uk
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TransitRadar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TransitRadar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TransitRadar
provider_slug: transitradar-co-uk
slug: transitradar-co-uk-domain-security
source_filename: transitradar-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transitradar.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:40:43 2027 GMT\n  hsts: false\ndomains:\n- domain: transitradar.co.uk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transitradar-co-uk/security/transitradar-co-uk-domain-security.yml
summary_line: TLSv1.3
tags:
- Transportation
- Real-Time Data
- United Kingdom
- Public APIs
- Open Data
---
