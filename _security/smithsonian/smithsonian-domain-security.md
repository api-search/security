---
api_specs:
- filename: smithsonian-content-api-openapi.yml
  format: yaml
  label: Smithsonian Institution Content API
  slug: smithsonian-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithsonian/openapi/smithsonian-content-api-openapi.yml
- filename: smithsonian-metrics-api-openapi.yml
  format: yaml
  label: Smithsonian Institution Metrics API
  slug: smithsonian-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithsonian/openapi/smithsonian-metrics-api-openapi.yml
- filename: smithsonian-search-api-openapi.yml
  format: yaml
  label: Smithsonian Institution Search API
  slug: smithsonian-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smithsonian/openapi/smithsonian-search-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "ssl.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: si.edu
  spf: true
hosts:
- cert_expires: Feb  9 08:33:18 2027 GMT
  host: www.si.edu
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: edan.si.edu
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 15:21:14 2027 GMT
  host: api.si.edu
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smithsonian Institution Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smithsonian Institution, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Smithsonian Institution
provider_slug: smithsonian
slug: smithsonian-domain-security
source_filename: smithsonian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.si.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:33:18 2027 GMT\n  hsts: null\n- host: edan.si.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: false\n- host: api.si.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 15:21:14 2027 GMT\n  hsts: null\ndomains:\n- domain: si.edu\n  dnssec: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smithsonian/security/smithsonian-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Museums
- Open Access
- Cultural Heritage
- Collection
- Image
- 3D Models
- Public Domain
- CC0
---
