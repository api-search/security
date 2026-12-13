---
api_specs:
- filename: cinemark-holdings-openapi-generated.yml
  format: yaml
  label: Cinemark Holdings API
  slug: cinemark-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cinemark-holdings/openapi/_ae-authored/cinemark-holdings-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: cinemark.com
  spf: true
hosts:
- cert_expires: Feb  7 05:35:48 2027 GMT
  host: www.cinemark.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 09:02:31 2027 GMT
  host: investors.cinemark.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cinemark Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cinemark Holdings, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cinemark Holdings
provider_slug: cinemark-holdings
slug: cinemark-holdings-domain-security
source_filename: cinemark-holdings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cinemark.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:35:48 2027 GMT\n  hsts: false\n- host: investors.cinemark.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 09:02:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cinemark.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cinemark-holdings/security/cinemark-holdings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cinema
- Entertainment
- Loyalty
- Movie Theaters
- Ticketing
- Fortune 1000
---
