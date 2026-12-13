---
api_specs:
- filename: petpooja-menu-api-openapi.yml
  format: yaml
  label: Petpooja Menu API
  slug: petpooja-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petpooja/openapi/petpooja-menu-api-openapi.yml
- filename: petpooja-orders-api-openapi.yml
  format: yaml
  label: Petpooja Orders API
  slug: petpooja-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petpooja/openapi/petpooja-orders-api-openapi.yml
- filename: petpooja-stock-api-openapi.yml
  format: yaml
  label: Petpooja Stock API
  slug: petpooja-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petpooja/openapi/petpooja-stock-api-openapi.yml
- filename: petpooja-stores-api-openapi.yml
  format: yaml
  label: Petpooja Stores API
  slug: petpooja-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petpooja/openapi/petpooja-stores-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: petpooja.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: apiary.io
  spf: true
hosts:
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: www.petpooja.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: onlineorderingapisv210.docs.apiary.io
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: qle1yy2ydc.execute-api.ap-southeast-1.amazonaws.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Petpooja Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Petpooja, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Petpooja
provider_slug: petpooja
slug: petpooja-domain-security
source_filename: petpooja-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.petpooja.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: onlineorderingapisv210.docs.apiary.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\n- host: qle1yy2ydc.execute-api.ap-southeast-1.amazonaws.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: petpooja.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: apiary.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/petpooja/security/petpooja-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Point-of-Sale
- Online Ordering
- Menus
- Food Delivery
---
