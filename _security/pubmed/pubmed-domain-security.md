---
api_specs:
- filename: pubmed-history-api-openapi.yml
  format: yaml
  label: PubMed History API
  slug: pubmed-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubmed/openapi/pubmed-history-api-openapi.yml
- filename: pubmed-info-api-openapi.yml
  format: yaml
  label: PubMed Info API
  slug: pubmed-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubmed/openapi/pubmed-info-api-openapi.yml
- filename: pubmed-links-api-openapi.yml
  format: yaml
  label: PubMed Links API
  slug: pubmed-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubmed/openapi/pubmed-links-api-openapi.yml
- filename: pubmed-retrieval-api-openapi.yml
  format: yaml
  label: PubMed Retrieval API
  slug: pubmed-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubmed/openapi/pubmed-retrieval-api-openapi.yml
- filename: pubmed-search-api-openapi.yml
  format: yaml
  label: PubMed Search API
  slug: pubmed-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubmed/openapi/pubmed-search-api-openapi.yml
- filename: pubmed-summary-api-openapi.yml
  format: yaml
  label: PubMed Summary API
  slug: pubmed-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubmed/openapi/pubmed-summary-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "sectigo.com"
  - 0 issue "entrust.net"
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
- cert_expires: Mar 14 16:31:19 2027 GMT
  host: pmc.ncbi.nlm.nih.gov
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
name: PubMed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PubMed, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PubMed
provider_slug: pubmed
slug: pubmed-domain-security
source_filename: pubmed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pmc.ncbi.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.ncbi.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eutils.ncbi.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nih.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - miro\n  - openai\n  - webex\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pubmed/security/pubmed-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Biomedical
- Life Sciences
- Research
- Literature
- Citations
- Abstracts
- Mesh
- Genomics
- PubMed
- NCBI
---
