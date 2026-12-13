---
api_specs:
- filename: distrokid-openapi-generated.yml
  format: yaml
  label: DistroKid API
  slug: distrokid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distrokid/openapi/_ae-authored/distrokid-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: distrokid.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: zendesk.com
  spf: true
hosts:
- cert_expires: Mar  8 17:17:52 2027 GMT
  host: distrokid.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 17:59:55 2027 GMT
  host: developer.zendesk.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DistroKid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DistroKid, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DistroKid
provider_slug: distrokid
slug: distrokid-domain-security
source_filename: distrokid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: distrokid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:17:52 2027 GMT\n  hsts: null\n- host: developer.zendesk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:59:55 2027 GMT\n  hsts: false\ndomains:\n- domain: distrokid.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: zendesk.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/distrokid/security/distrokid-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Music
- Music Distribution
- Digital Music
- Streaming
- Independent Artists
- Royalties
- Rights Management
- Content ID
- Music Mastering
- Music Videos
- Merchandise
- Subscription
- Creator Economy
---
