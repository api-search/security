---
api_specs:
- filename: realtor-com-openapi-generated.yml
  format: yaml
  label: Realtor.com API
  slug: realtor-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realtor-com/openapi/_ae-authored/realtor-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: realtor.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: listhub.com
  spf: true
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: www.realtor.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: realtor.com
  hsts: null
  https: true
  tls_version: TLSv1.2
- cert_expires: Mar  3 23:44:08 2027 GMT
  host: www.listhub.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Realtor.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Realtor.com, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Realtor.com
provider_slug: realtor-com
slug: realtor-com-domain-security
source_filename: realtor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.realtor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: null\n- host: realtor.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: null\n- host: www.listhub.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:44:08 2027 GMT\n  hsts: false\ndomains:\n- domain: realtor.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: listhub.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realtor-com/security/realtor-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- Property Listings
- MLS
- Housing
- Home Search
- Rentals
- Real Estate Agents
- Brokerage
- Lead Generation
- Listings Syndication
- Housing Market Data
- News Corp
- Move Inc
- CRM
---
