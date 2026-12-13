---
api_specs:
- filename: trackingtime-co-openapi-generated.yml
  format: yaml
  label: TrackingTime API
  slug: trackingtime-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingtime-co/openapi/_ae-authored/trackingtime-co-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: trackingtime.co
  spf: true
hosts:
- cert_expires: Dec 31 00:30:42 2026 GMT
  host: trackingtime.co
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TrackingTime Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrackingTime, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: TrackingTime
provider_slug: trackingtime-co
slug: trackingtime-co-domain-security
source_filename: trackingtime-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trackingtime.co\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 31 00:30:42 2026 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: trackingtime.co\n  dnssec: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trackingtime-co/security/trackingtime-co-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Company
- Time Tracking
- Software-as-a-Service
- Professional Services
- Integration
---
