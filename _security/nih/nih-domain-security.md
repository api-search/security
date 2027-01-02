---
api_specs:
- filename: nih-biosample-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) BioSample API
  slug: nih-biosample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-biosample-api-openapi.yml
- filename: nih-gene-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) Gene API
  slug: nih-gene-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-gene-api-openapi.yml
- filename: nih-genome-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) Genome API
  slug: nih-genome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-genome-api-openapi.yml
- filename: nih-organelle-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) Organelle API
  slug: nih-organelle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-organelle-api-openapi.yml
- filename: nih-prokaryote-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) Prokaryote API
  slug: nih-prokaryote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-prokaryote-api-openapi.yml
- filename: nih-stats-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) Stats API
  slug: nih-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-stats-api-openapi.yml
- filename: nih-studies-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) Studies API
  slug: nih-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-studies-api-openapi.yml
- filename: nih-taxonomy-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) Taxonomy API
  slug: nih-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-taxonomy-api-openapi.yml
- filename: nih-version-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) Version API
  slug: nih-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-version-api-openapi.yml
- filename: nih-virus-api-openapi.yml
  format: yaml
  label: National Institutes of Health (NIH) Virus API
  slug: nih-virus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nih/openapi/nih-virus-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "identrust.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "amazon.com"
  - 0 issue "globalsign.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nih.gov
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - miro
  - openai
  - webex
hosts:
- cert_expires: Mar 16 11:49:12 2027 GMT
  host: www.nih.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 16:31:19 2027 GMT
  host: www.ncbi.nlm.nih.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 16:31:19 2027 GMT
  host: eutils.ncbi.nlm.nih.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National Institutes of Health (NIH) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Institutes of Health (NIH), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Institutes of Health (NIH)
provider_slug: nih
slug: nih-domain-security
source_filename: nih-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 11:49:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.ncbi.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eutils.ncbi.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nih.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"identrust.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - miro\n  - openai\n  - webex\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nih/security/nih-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Biomedical
- Research
- PubMed
- Clinical Trials
- PubChem
- Genomics
- Health
- Science
- Government
---
