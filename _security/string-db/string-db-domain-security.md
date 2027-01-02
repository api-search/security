---
api_specs:
- filename: string-db-annotation-api-openapi.yml
  format: yaml
  label: STRING Annotation API
  slug: string-db-annotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-annotation-api-openapi.yml
- filename: string-db-enrichment-api-openapi.yml
  format: yaml
  label: STRING Enrichment API
  slug: string-db-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-enrichment-api-openapi.yml
- filename: string-db-homology-api-openapi.yml
  format: yaml
  label: STRING Homology API
  slug: string-db-homology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-homology-api-openapi.yml
- filename: string-db-identifiers-api-openapi.yml
  format: yaml
  label: STRING Identifiers API
  slug: string-db-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-identifiers-api-openapi.yml
- filename: string-db-network-api-openapi.yml
  format: yaml
  label: STRING Network API
  slug: string-db-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-network-api-openapi.yml
- filename: string-db-utility-api-openapi.yml
  format: yaml
  label: STRING Utility API
  slug: string-db-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-utility-api-openapi.yml
- filename: string-db-valuesranks-api-openapi.yml
  format: yaml
  label: STRING Valuesranks API
  slug: string-db-valuesranks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-valuesranks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: string-db.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 10:57:56 2027 GMT
  host: www.string-db.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 10:57:56 2027 GMT
  host: string-db.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: STRING Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for STRING, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: STRING
provider_slug: string-db
slug: string-db-domain-security
source_filename: string-db-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.string-db.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:57:56 2027 GMT\n  hsts: false\n- host: string-db.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:57:56 2027 GMT\n  hsts: false\ndomains:\n- domain: string-db.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/string-db/security/string-db-domain-security.yml
summary_line: TLSv1.3
tags:
- Bioinformatics
- Proteins
- Genomics
- Life Sciences
- Research
- Open Data
---
