---
api_specs:
- filename: politecnico-di-milano-catalog-api-openapi.yml
  format: yaml
  label: Politecnico di Milano Catalog API
  slug: politecnico-di-milano-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/politecnico-di-milano/openapi/politecnico-di-milano-catalog-api-openapi.yml
- filename: politecnico-di-milano-distributions-api-openapi.yml
  format: yaml
  label: Politecnico di Milano Distributions API
  slug: politecnico-di-milano-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/politecnico-di-milano/openapi/politecnico-di-milano-distributions-api-openapi.yml
- filename: politecnico-di-milano-federation-api-openapi.yml
  format: yaml
  label: Politecnico di Milano Federation API
  slug: politecnico-di-milano-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/politecnico-di-milano/openapi/politecnico-di-milano-federation-api-openapi.yml
- filename: politecnico-di-milano-harvesting-api-openapi.yml
  format: yaml
  label: Politecnico di Milano Harvesting API
  slug: politecnico-di-milano-harvesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/politecnico-di-milano/openapi/politecnico-di-milano-harvesting-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: polimi.it
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: garr.it
  spf: true
hosts:
- cert_expires: May 14 00:57:33 2027 GMT
  host: www.polimi.it
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 14 18:40:45 2027 GMT
  host: www.idem.garr.it
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 13 07:40:40 2027 GMT
  host: md.idem.garr.it
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Politecnico di Milano Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Politecnico di Milano, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Politecnico di Milano
provider_slug: politecnico-di-milano
slug: politecnico-di-milano-domain-security
source_filename: politecnico-di-milano-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.polimi.it\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 00:57:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.idem.garr.it\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 18:40:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: md.idem.garr.it\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:40:40 2027 GMT\n  hsts: null\ndomains:\n- domain: polimi.it\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: garr.it\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/politecnico-di-milano/security/politecnico-di-milano-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Technical University
- Research
- Open Data
- Research Repository
- Course Catalog
- Identity Federation
- OAI-PMH
- Shibboleth
- DCAT
- Italy
- Europe
---
