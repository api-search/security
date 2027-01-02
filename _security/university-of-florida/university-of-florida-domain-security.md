---
api_specs:
- filename: university-of-florida-analytics-api-openapi.yml
  format: yaml
  label: University of Florida Analytics API
  slug: university-of-florida-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-analytics-api-openapi.yml
- filename: university-of-florida-discovery-api-openapi.yml
  format: yaml
  label: University of Florida Discovery API
  slug: university-of-florida-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-discovery-api-openapi.yml
- filename: university-of-florida-filters-api-openapi.yml
  format: yaml
  label: University of Florida Filters API
  slug: university-of-florida-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-filters-api-openapi.yml
- filename: university-of-florida-harvest-api-openapi.yml
  format: yaml
  label: University of Florida Harvest API
  slug: university-of-florida-harvest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-harvest-api-openapi.yml
- filename: university-of-florida-item-api-openapi.yml
  format: yaml
  label: University of Florida Item API
  slug: university-of-florida-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-item-api-openapi.yml
- filename: university-of-florida-schedule-api-openapi.yml
  format: yaml
  label: University of Florida Schedule API
  slug: university-of-florida-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-schedule-api-openapi.yml
- filename: university-of-florida-search-api-openapi.yml
  format: yaml
  label: University of Florida Search API
  slug: university-of-florida-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-florida/openapi/university-of-florida-search-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: ufl.edu
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: incommon.org
  spf: true
hosts:
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: www.ufl.edu
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: it.ufl.edu
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 27 12:33:35 2027 GMT
  host: mdq.incommon.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Florida Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Florida, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: University of Florida
provider_slug: university-of-florida
slug: university-of-florida-domain-security
source_filename: university-of-florida-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ufl.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: false\n- host: it.ufl.edu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: false\n- host: mdq.incommon.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 12:33:35 2027 GMT\n  hsts: false\ndomains:\n- domain: ufl.edu\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: incommon.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-florida/security/university-of-florida-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Public Research University
- United States
- Florida
- Association of American Universities
- Course Catalog
- Digital Collections
- Library
- Research Data
- Identity Federation
- OAI-PMH
- Research Computing
---
