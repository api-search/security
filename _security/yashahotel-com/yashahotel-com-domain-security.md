---
api_specs:
- filename: yashahotel-com-availability-api-openapi.yml
  format: yaml
  label: Yasha Hotel Availability API
  slug: yashahotel-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yashahotel-com/openapi/yashahotel-com-availability-api-openapi.yml
- filename: yashahotel-com-rooms-api-openapi.yml
  format: yaml
  label: Yasha Hotel Rooms API
  slug: yashahotel-com-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yashahotel-com/openapi/yashahotel-com-rooms-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: yashahotel.com
  spf: true
hosts:
- cert_expires: Jan  9 18:32:15 2027 GMT
  host: yashahotel.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Yasha Hotel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yasha Hotel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Yasha Hotel
provider_slug: yashahotel-com
slug: yashahotel-com-domain-security
source_filename: yashahotel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yashahotel.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 18:32:15 2027 GMT\n  hsts: false\ndomains:\n- domain: yashahotel.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yashahotel-com/security/yashahotel-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Hotels
- Hospitality
- Luxembourg
- Travel
- Accommodation
---
