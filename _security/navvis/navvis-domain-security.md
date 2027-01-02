---
api_specs:
- filename: navvis-openapi-generated.yml
  format: yaml
  label: NavVis API
  slug: navvis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navvis/openapi/_ae-authored/navvis-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: navvis.com
  spf: true
hosts:
- cert_expires: Feb  1 22:55:57 2027 GMT
  host: www.navvis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NavVis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NavVis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NavVis
provider_slug: navvis
slug: navvis-domain-security
source_filename: navvis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.navvis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:55:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: navvis.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/navvis/security/navvis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Indoor Mapping
- Digital Twin
- 3D Scanning
- Construction
---
