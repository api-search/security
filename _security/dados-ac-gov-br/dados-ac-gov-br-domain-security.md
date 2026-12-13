---
api_specs:
- filename: dados-ac-gov-br-openapi-generated.yml
  format: yaml
  label: Acre Open Data API
  slug: dados-ac-gov-br-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dados-ac-gov-br/openapi/_ae-authored/dados-ac-gov-br-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: ac.gov.br
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: ckan.org
  spf: true
hosts:
- cert_expires: Feb 17 14:16:15 2027 GMT
  host: dados.ac.gov.br
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 11:23:32 2027 GMT
  host: docs.ckan.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  1 09:23:45 2027 GMT
  host: demo.ckan.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Acre Open Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acre Open Data, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Acre Open Data
provider_slug: dados-ac-gov-br
slug: dados-ac-gov-br-domain-security
source_filename: dados-ac-gov-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dados.ac.gov.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:16:15 2027 GMT\n  hsts: false\n- host: docs.ckan.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:23:32 2027 GMT\n  hsts: false\n- host: demo.ckan.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 09:23:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ac.gov.br\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: ckan.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dados-ac-gov-br/security/dados-ac-gov-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Open Data
- CKAN
- Data Catalog
- DCAT
- Government Data
- Open Data Portal
- State Government
- Brazil
---
