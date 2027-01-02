---
api_specs:
- filename: university-of-bonn-datasets-api-openapi.yml
  format: yaml
  label: University of Bonn Datasets API
  slug: university-of-bonn-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bonn/openapi/university-of-bonn-datasets-api-openapi.yml
- filename: university-of-bonn-info-api-openapi.yml
  format: yaml
  label: University of Bonn Info API
  slug: university-of-bonn-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bonn/openapi/university-of-bonn-info-api-openapi.yml
- filename: university-of-bonn-metrics-api-openapi.yml
  format: yaml
  label: University of Bonn Metrics API
  slug: university-of-bonn-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bonn/openapi/university-of-bonn-metrics-api-openapi.yml
- filename: university-of-bonn-search-api-openapi.yml
  format: yaml
  label: University of Bonn Search API
  slug: university-of-bonn-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bonn/openapi/university-of-bonn-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "harica.gr"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "pki.dfn.de"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uni-bonn.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 14 10:04:53 2027 GMT
  host: www.uni-bonn.de
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 08:10:18 2027 GMT
  host: www.hrz.uni-bonn.de
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 12:06:11 2027 GMT
  host: bonndata.uni-bonn.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Bonn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Bonn, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Bonn
provider_slug: university-of-bonn
slug: university-of-bonn-domain-security
source_filename: university-of-bonn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uni-bonn.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 10:04:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: www.hrz.uni-bonn.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:10:18 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: bonndata.uni-bonn.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:06:11 2027 GMT\n  hsts: false\ndomains:\n- domain: uni-bonn.de\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"pki.dfn.de\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 3\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-bonn/security/university-of-bonn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Germany
- Public Research University
- Research Data
- Open Data
- Open Science
- Institutional Repository
- Dataverse
- OAI-PMH
- Identity Federation
- Shibboleth
- DFN-AAI
- Research Computing
- Scholarly Publishing
---
