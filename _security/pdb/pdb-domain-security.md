---
api_specs:
- filename: pdb-metadata-service-api-openapi.yml
  format: yaml
  label: RCSB PDB Metadata Service API
  slug: pdb-metadata-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdb/openapi/pdb-metadata-service-api-openapi.yml
- filename: pdb-search-service-api-openapi.yml
  format: yaml
  label: RCSB PDB Search Service API
  slug: pdb-search-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdb/openapi/pdb-search-service-api-openapi.yml
- filename: pdb-suggest-service-api-openapi.yml
  format: yaml
  label: RCSB PDB Suggest Service API
  slug: pdb-suggest-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdb/openapi/pdb-suggest-service-api-openapi.yml
- filename: pdb-general-api-openapi.yml
  format: yaml
  label: RCSB PDB General API
  slug: pdb-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdb/openapi/pdb-general-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 iodef "mailto:it@rcsb.org"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rcsb.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  4 20:50:10 2027 GMT
  host: www.rcsb.org
  hsts: true
  hsts_max_age: 16000000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 21:04:02 2027 GMT
  host: data.rcsb.org
  hsts: true
  hsts_max_age: 16000000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 20:50:12 2027 GMT
  host: sequence-coordinates.rcsb.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RCSB PDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RCSB PDB, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RCSB PDB
provider_slug: pdb
slug: pdb-domain-security
source_filename: pdb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rcsb.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 20:50:10 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\n- host: data.rcsb.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 21:04:02 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\n- host: sequence-coordinates.rcsb.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 20:50:12 2027 GMT\n  hsts: null\ndomains:\n- domain: rcsb.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:it@rcsb.org\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdb/security/pdb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Structural Biology
- Proteomics
- Bioinformatics
- Genomics
- Life Sciences
- Open Data
- Research
- Macromolecules
- Crystallography
- NMR
- Research Data
---
