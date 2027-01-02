---
api_specs:
- filename: indico-data-authentication-api-openapi.yml
  format: yaml
  label: Indico Data Authentication API
  slug: indico-data-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indico-data/openapi/indico-data-authentication-api-openapi.yml
- filename: indico-data-datasets-api-openapi.yml
  format: yaml
  label: Indico Data Datasets API
  slug: indico-data-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indico-data/openapi/indico-data-datasets-api-openapi.yml
- filename: indico-data-storage-api-openapi.yml
  format: yaml
  label: Indico Data Storage API
  slug: indico-data-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indico-data/openapi/indico-data-storage-api-openapi.yml
- filename: indico-data-submissions-api-openapi.yml
  format: yaml
  label: Indico Data Submissions API
  slug: indico-data-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indico-data/openapi/indico-data-submissions-api-openapi.yml
- filename: indico-data-workflows-api-openapi.yml
  format: yaml
  label: Indico Data Workflows API
  slug: indico-data-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indico-data/openapi/indico-data-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: indicodata.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - miro
  - openai
- bimi: false
  caa:
  - 128 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: indico.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar 13 03:24:09 2027 GMT
  host: indicodata.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 17:48:02 2027 GMT
  host: developer.indicodata.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.indico.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Indico Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indico Data, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Indico Data
provider_slug: indico-data
slug: indico-data-domain-security
source_filename: indico-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: indicodata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 03:24:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.indicodata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 17:48:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.indico.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: indicodata.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: indico.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indico-data/security/indico-data-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Intelligent Document Processing
- Intelligent Process Automation
- Document AI
- Machine Learning
- Unstructured Data
- Data Extraction
- Insurance
---
