---
api_specs:
- filename: united-states-national-library-of-medicine-metadata-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine Metadata API
  slug: united-states-national-library-of-medicine-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-metadata-api-openapi.yml
- filename: united-states-national-library-of-medicine-studies-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine Studies API
  slug: united-states-national-library-of-medicine-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-studies-api-openapi.yml
- filename: united-states-national-library-of-medicine-blast-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine BLAST API
  slug: united-states-national-library-of-medicine-blast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-blast-api-openapi.yml
- filename: united-states-national-library-of-medicine-fetch-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine Fetch API
  slug: united-states-national-library-of-medicine-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-fetch-api-openapi.yml
- filename: united-states-national-library-of-medicine-gene-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine Gene API
  slug: united-states-national-library-of-medicine-gene-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-gene-api-openapi.yml
- filename: united-states-national-library-of-medicine-genome-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine Genome API
  slug: united-states-national-library-of-medicine-genome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-genome-api-openapi.yml
- filename: united-states-national-library-of-medicine-info-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine Info API
  slug: united-states-national-library-of-medicine-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-info-api-openapi.yml
- filename: united-states-national-library-of-medicine-link-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine Link API
  slug: united-states-national-library-of-medicine-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-link-api-openapi.yml
- filename: united-states-national-library-of-medicine-search-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine Search API
  slug: united-states-national-library-of-medicine-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-search-api-openapi.yml
- filename: united-states-national-library-of-medicine-taxonomy-api-openapi.yml
  format: yaml
  label: United States National Library of Medicine Taxonomy API
  slug: united-states-national-library-of-medicine-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-states-national-library-of-medicine/openapi/united-states-national-library-of-medicine-taxonomy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "identrust.com"
  - 0 issuewild "letsencrypt.org"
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
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "godaddy.com"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: clinicaltrials.gov
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: www.nlm.nih.gov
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
- cert_expires: Mar 12 14:40:27 2027 GMT
  host: clinicaltrials.gov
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
name: United States National Library of Medicine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United States National Library of Medicine, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: United States National Library of Medicine
provider_slug: united-states-national-library-of-medicine
slug: united-states-national-library-of-medicine-domain-security
source_filename: united-states-national-library-of-medicine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.ncbi.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: clinicaltrials.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 14:40:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nih.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"identrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\
  \ []\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: clinicaltrials.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"godaddy.com\"\n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-states-national-library-of-medicine/security/united-states-national-library-of-medicine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Biomedical Research
- Healthcare
- Genomics
- Literature
---
