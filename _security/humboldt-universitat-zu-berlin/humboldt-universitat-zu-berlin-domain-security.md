---
api_specs:
- filename: humboldt-universitat-zu-berlin-core-api-openapi.yml
  format: yaml
  label: edoc-Server DSpace REST API
  slug: edoc-rest
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humboldt-universitat-zu-berlin/openapi/humboldt-universitat-zu-berlin-core-api-openapi.yml
- filename: humboldt-universitat-zu-berlin-oai-pmh-api-openapi.yml
  format: yaml
  label: edoc-Server OAI-PMH 2.0 Interface
  slug: edoc-oai
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humboldt-universitat-zu-berlin/openapi/humboldt-universitat-zu-berlin-oai-pmh-api-openapi.yml
- filename: humboldt-universitat-zu-berlin-annotations-api-openapi.yml
  format: yaml
  label: Humboldt-Universität zu Berlin Annotations API
  slug: humboldt-universitat-zu-berlin-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humboldt-universitat-zu-berlin/openapi/humboldt-universitat-zu-berlin-annotations-api-openapi.yml
- filename: humboldt-universitat-zu-berlin-corpora-api-openapi.yml
  format: yaml
  label: Humboldt-Universität zu Berlin Corpora API
  slug: humboldt-universitat-zu-berlin-corpora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humboldt-universitat-zu-berlin/openapi/humboldt-universitat-zu-berlin-corpora-api-openapi.yml
- filename: humboldt-universitat-zu-berlin-documents-api-openapi.yml
  format: yaml
  label: Humboldt-Universität zu Berlin Documents API
  slug: humboldt-universitat-zu-berlin-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humboldt-universitat-zu-berlin/openapi/humboldt-universitat-zu-berlin-documents-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hu-berlin.de
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
hosts:
- cert_expires: Jun 20 04:44:47 2027 GMT
  host: www.hu-berlin.de
  hsts: true
  hsts_max_age: 63115200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 21 00:21:43 2027 GMT
  host: edoc-info.hu-berlin.de
  hsts: true
  hsts_max_age: 63115200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:07:56 2027 GMT
  host: edoc.hu-berlin.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Humboldt-Universität zu Berlin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humboldt-Universität zu Berlin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Humboldt-Universität zu Berlin
provider_slug: humboldt-universitat-zu-berlin
slug: humboldt-universitat-zu-berlin-domain-security
source_filename: humboldt-universitat-zu-berlin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hu-berlin.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 04:44:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63115200\n- host: edoc-info.hu-berlin.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 00:21:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63115200\n- host: edoc.hu-berlin.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:07:56 2027 GMT\n  hsts: false\ndomains:\n- domain: hu-berlin.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humboldt-universitat-zu-berlin/security/humboldt-universitat-zu-berlin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Germany
- Berlin
- Institutional Repository
- Research Data
- Open Access
- Library
- Identity Federation
- OAI-PMH
- DataCite
- Shibboleth
- Corpus Linguistics
---
