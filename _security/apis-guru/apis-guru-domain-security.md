---
api_specs:
- filename: apis-guru-apis-api-openapi.yml
  format: yaml
  label: APIs.guru APIs API
  slug: apis-guru-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apis-guru/openapi/apis-guru-apis-api-openapi.yml
- filename: apis-guru-documents-api-openapi.yml
  format: yaml
  label: APIs.guru Documents API
  slug: apis-guru-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apis-guru/openapi/apis-guru-documents-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: apis.guru
  spf: true
- caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: googleapis.com
  spf: true
hosts:
- cert_expires: Mar  7 09:04:59 2027 GMT
  host: apis.guru
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 18 21:07:26 2027 GMT
  host: api.apis.guru
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 26 08:28:39 2027 GMT
  host: docs.googleapis.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: APIs.guru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIs.guru, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: APIs.guru
provider_slug: apis-guru
slug: apis-guru-domain-security
source_filename: apis-guru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apis.guru\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:04:59 2027 GMT\n  hsts: false\n- host: api.apis.guru\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 21:07:26 2027 GMT\n  hsts: null\n- host: docs.googleapis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:28:39 2027 GMT\n  hsts: null\ndomains:\n- domain: apis.guru\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: googleapis.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apis-guru/security/apis-guru-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- API Catalog
- API Directory
- API Discovery
- Community
- GraphQL
- Open Source
- OpenAPI
---
