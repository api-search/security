---
api_specs:
- filename: ariba-guided-buying-requisitions-api-openapi.yml
  format: yaml
  label: Ariba Guided Buying Requisitions API
  slug: ariba-guided-buying-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba-guided-buying/openapi/ariba-guided-buying-requisitions-api-openapi.yml
- filename: ariba-guided-buying-shops-api-openapi.yml
  format: yaml
  label: Ariba Guided Buying Shops API
  slug: ariba-guided-buying-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba-guided-buying/openapi/ariba-guided-buying-shops-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sap.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: ariba.com
  spf: true
hosts:
- cert_expires: Jun  1 23:59:59 2027 GMT
  host: www.sap.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: developer.ariba.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: help.sap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ariba Guided Buying Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ariba Guided Buying, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ariba Guided Buying
provider_slug: ariba-guided-buying
slug: ariba-guided-buying-domain-security
source_filename: ariba-guided-buying-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sap.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 23:59:59 2027 GMT\n  hsts: null\n- host: developer.ariba.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: help.sap.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sap.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n- domain: ariba.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ariba-guided-buying/security/ariba-guided-buying-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Catalog
- ERP
- Procurement
- Requisitions
- SAP
- Supply Chain
---
