---
api_specs:
- filename: menorprecohoje-com-br-discovery-api-openapi.yml
  format: yaml
  label: Menor Preço Hoje Discovery API
  slug: menorprecohoje-com-br-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/menorprecohoje-com-br/openapi/menorprecohoje-com-br-discovery-api-openapi.yml
- filename: menorprecohoje-com-br-markets-api-openapi.yml
  format: yaml
  label: Menor Preço Hoje Markets API
  slug: menorprecohoje-com-br-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/menorprecohoje-com-br/openapi/menorprecohoje-com-br-markets-api-openapi.yml
- filename: menorprecohoje-com-br-offers-api-openapi.yml
  format: yaml
  label: Menor Preço Hoje Offers API
  slug: menorprecohoje-com-br-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/menorprecohoje-com-br/openapi/menorprecohoje-com-br-offers-api-openapi.yml
- filename: menorprecohoje-com-br-temporal-api-openapi.yml
  format: yaml
  label: Menor Preço Hoje Temporal API
  slug: menorprecohoje-com-br-temporal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/menorprecohoje-com-br/openapi/menorprecohoje-com-br-temporal-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: menorprecohoje.com.br
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 21:10:26 2027 GMT
  host: menorprecohoje.com.br
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 09:01:15 2027 GMT
  host: www.menorprecohoje.com.br
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 09:01:15 2027 GMT
  host: api.menorprecohoje.com.br
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Menor Preço Hoje Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Menor Preço Hoje, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Menor Preço Hoje
provider_slug: menorprecohoje-com-br
slug: menorprecohoje-com-br-domain-security
source_filename: menorprecohoje-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: menorprecohoje.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:10:26 2027 GMT\n  hsts: false\n- host: www.menorprecohoje.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:01:15 2027 GMT\n  hsts: false\n- host: api.menorprecohoje.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:01:15 2027 GMT\n  hsts: null\ndomains:\n- domain: menorprecohoje.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/menorprecohoje-com-br/security/menorprecohoje-com-br-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Price Comparison
- Brazilian
- Retail Tech
- Consumer Platform
---
