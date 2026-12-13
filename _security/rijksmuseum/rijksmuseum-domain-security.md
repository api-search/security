---
api_specs:
- filename: rijksmuseum-collection-api-openapi.yml
  format: yaml
  label: Rijksmuseum Collection API
  slug: rijksmuseum-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijksmuseum/openapi/rijksmuseum-collection-api-openapi.yml
- filename: rijksmuseum-images-api-openapi.yml
  format: yaml
  label: Rijksmuseum Images API
  slug: rijksmuseum-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijksmuseum/openapi/rijksmuseum-images-api-openapi.yml
- filename: rijksmuseum-object-details-api-openapi.yml
  format: yaml
  label: Rijksmuseum Object Details API
  slug: rijksmuseum-object-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijksmuseum/openapi/rijksmuseum-object-details-api-openapi.yml
- filename: rijksmuseum-user-generated-content-api-openapi.yml
  format: yaml
  label: Rijksmuseum User Generated Content API
  slug: rijksmuseum-user-generated-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijksmuseum/openapi/rijksmuseum-user-generated-content-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "harica.gr"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: rijksmuseum.nl
  spf: true
hosts:
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: www.rijksmuseum.nl
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: data.rijksmuseum.nl
  hsts: true
  hsts_max_age: 10886400
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rijksmuseum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rijksmuseum, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Rijksmuseum
provider_slug: rijksmuseum
slug: rijksmuseum-domain-security
source_filename: rijksmuseum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rijksmuseum.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: data.rijksmuseum.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: rijksmuseum.nl\n  dnssec: true\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rijksmuseum/security/rijksmuseum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Museums
- Cultural Heritage
- Open Data
- Linked Data
- OAI-PMH
- IIIF
- Dutch Heritage
- Public APIs
- Art
---
