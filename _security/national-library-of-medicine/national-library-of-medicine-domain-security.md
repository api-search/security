---
api_specs:
- filename: national-library-of-medicine-discovery-api-openapi.yml
  format: yaml
  label: National Library of Medicine Discovery API
  slug: national-library-of-medicine-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-library-of-medicine/openapi/national-library-of-medicine-discovery-api-openapi.yml
- filename: national-library-of-medicine-history-api-openapi.yml
  format: yaml
  label: National Library of Medicine History API
  slug: national-library-of-medicine-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-library-of-medicine/openapi/national-library-of-medicine-history-api-openapi.yml
- filename: national-library-of-medicine-retrieve-api-openapi.yml
  format: yaml
  label: National Library of Medicine Retrieve API
  slug: national-library-of-medicine-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-library-of-medicine/openapi/national-library-of-medicine-retrieve-api-openapi.yml
- filename: national-library-of-medicine-search-api-openapi.yml
  format: yaml
  label: National Library of Medicine Search API
  slug: national-library-of-medicine-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-library-of-medicine/openapi/national-library-of-medicine-search-api-openapi.yml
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
  spf: false
  tls_rpt: false
  txt_verifications: []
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
name: National Library of Medicine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Library of Medicine, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: National Library of Medicine
provider_slug: national-library-of-medicine
slug: national-library-of-medicine-domain-security
source_filename: national-library-of-medicine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.ncbi.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eutils.ncbi.nlm.nih.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 16:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nih.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"entrust.net\"\n  spf: false\n  txt_verifications: []\n  mx: 8\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-library-of-medicine/security/national-library-of-medicine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Health
- Library
- Medicine
---
