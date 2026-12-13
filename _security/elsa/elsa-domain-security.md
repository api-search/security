---
api_specs:
- filename: elsa-scripted-api-openapi.yml
  format: yaml
  label: ELSA Scripted API
  slug: elsa-scripted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elsa/openapi/elsa-scripted-api-openapi.yml
- filename: elsa-unscripted-api-openapi.yml
  format: yaml
  label: ELSA Unscripted API
  slug: elsa-unscripted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elsa/openapi/elsa-unscripted-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: elsaspeak.com
  spf: false
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: elsanow.co
  spf: false
hosts:
- cert_expires: Jan 30 06:32:45 2027 GMT
  host: www.elsaspeak.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  3 03:18:53 2027 GMT
  host: api-external-doc.elsanow.co
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  2 19:15:11 2027 GMT
  host: api.elsanow.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ELSA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ELSA, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: ELSA
provider_slug: elsa
slug: elsa-domain-security
source_filename: elsa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elsaspeak.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:32:45 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api-external-doc.elsanow.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 03:18:53 2027 GMT\n  hsts: false\n- host: api.elsanow.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 19:15:11 2027 GMT\n  hsts: null\ndomains:\n- domain: elsaspeak.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: elsanow.co\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elsa/security/elsa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Speech Assessment
- Pronunciation
- Speech Recognition
- Language Learning
- Artificial Intelligence
---
