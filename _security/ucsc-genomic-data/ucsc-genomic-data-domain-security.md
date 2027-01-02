---
api_specs:
- filename: ucsc-genomic-data-genomes-api-openapi.yml
  format: yaml
  label: UCSC Genomic Data Genomes API
  slug: ucsc-genomic-data-genomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsc-genomic-data/openapi/ucsc-genomic-data-genomes-api-openapi.yml
- filename: ucsc-genomic-data-hubs-api-openapi.yml
  format: yaml
  label: UCSC Genomic Data Hubs API
  slug: ucsc-genomic-data-hubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsc-genomic-data/openapi/ucsc-genomic-data-hubs-api-openapi.yml
- filename: ucsc-genomic-data-search-api-openapi.yml
  format: yaml
  label: UCSC Genomic Data Search API
  slug: ucsc-genomic-data-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsc-genomic-data/openapi/ucsc-genomic-data-search-api-openapi.yml
- filename: ucsc-genomic-data-sequences-api-openapi.yml
  format: yaml
  label: UCSC Genomic Data Sequences API
  slug: ucsc-genomic-data-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsc-genomic-data/openapi/ucsc-genomic-data-sequences-api-openapi.yml
- filename: ucsc-genomic-data-tracks-api-openapi.yml
  format: yaml
  label: UCSC Genomic Data Tracks API
  slug: ucsc-genomic-data-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsc-genomic-data/openapi/ucsc-genomic-data-tracks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ucsc.edu
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar 11 11:50:25 2027 GMT
  host: ucsc.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 23:40:43 2027 GMT
  host: genome.ucsc.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 23:40:43 2027 GMT
  host: api.genome.ucsc.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UCSC Genomic Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UCSC Genomic Data, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UCSC Genomic Data
provider_slug: ucsc-genomic-data
slug: ucsc-genomic-data-domain-security
source_filename: ucsc-genomic-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ucsc.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 11:50:25 2027 GMT\n  hsts: null\n- host: genome.ucsc.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:40:43 2027 GMT\n  hsts: false\n- host: api.genome.ucsc.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:40:43 2027 GMT\n  hsts: false\ndomains:\n- domain: ucsc.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ucsc-genomic-data/security/ucsc-genomic-data-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Genomics
- Bioinformatics
- DNA
- Biology
- Research
- Open Science
---
