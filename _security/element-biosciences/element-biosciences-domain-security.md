---
api_specs:
- filename: element-biosciences-executionservice-api-openapi.yml
  format: yaml
  label: Element Biosciences Execution Service API
  slug: element-biosciences-executionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/element-biosciences/openapi/element-biosciences-executionservice-api-openapi.yml
- filename: element-biosciences-instrumentservice-api-openapi.yml
  format: yaml
  label: Element Biosciences Instrument Service API
  slug: element-biosciences-instrumentservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/element-biosciences/openapi/element-biosciences-instrumentservice-api-openapi.yml
- filename: element-biosciences-runservice-api-openapi.yml
  format: yaml
  label: Element Biosciences Run Service API
  slug: element-biosciences-runservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/element-biosciences/openapi/element-biosciences-runservice-api-openapi.yml
- filename: element-biosciences-storageconnectionservice-api-openapi.yml
  format: yaml
  label: Element Biosciences Storage Connection Service API
  slug: element-biosciences-storageconnectionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/element-biosciences/openapi/element-biosciences-storageconnectionservice-api-openapi.yml
- filename: element-biosciences-auth-service-api-openapi.yml
  format: yaml
  label: Element Biosciences Auth Service API
  slug: element-biosciences-auth-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/element-biosciences/openapi/element-biosciences-auth-service-api-openapi.yml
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
  domain: elementbiosciences.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elembio.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 23:39:49 2027 GMT
  host: www.elementbiosciences.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: docs.elembio.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 19:59:10 2027 GMT
  host: cloud-api.usw2.elembio.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Element Biosciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Element Biosciences, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Element Biosciences
provider_slug: element-biosciences
slug: element-biosciences-domain-security
source_filename: element-biosciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elementbiosciences.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:39:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.elembio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: false\n- host: cloud-api.usw2.elembio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 19:59:10 2027 GMT\n  hsts: null\ndomains:\n- domain: elementbiosciences.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: elembio.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/element-biosciences/security/element-biosciences-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Genomics
- DNA Sequencing
- Life Sciences
- Bioinformatics
- Multiomics
- Laboratory
- Scientific Instruments
- Cloud Storage
- Biotechnology
---
