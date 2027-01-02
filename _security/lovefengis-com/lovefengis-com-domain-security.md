---
api_specs:
- filename: lovefengis-com-batch-api-openapi.yml
  format: yaml
  label: lovefengis-com Batch API
  slug: lovefengis-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lovefengis-com/openapi/lovefengis-com-batch-api-openapi.yml
- filename: lovefengis-com-catalog-api-openapi.yml
  format: yaml
  label: lovefengis-com Catalog API
  slug: lovefengis-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lovefengis-com/openapi/lovefengis-com-catalog-api-openapi.yml
- filename: lovefengis-com-jobs-api-openapi.yml
  format: yaml
  label: lovefengis-com Jobs API
  slug: lovefengis-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lovefengis-com/openapi/lovefengis-com-jobs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lovefengis.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 22 01:06:32 2027 GMT
  host: lovefengis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 09:54:19 2027 GMT
  host: sandbox.lovefengis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: lovefengis-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lovefengis-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: lovefengis-com
provider_slug: lovefengis-com
slug: lovefengis-com-domain-security
source_filename: lovefengis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lovefengis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 01:06:32 2027 GMT\n  hsts: null\n- host: sandbox.lovefengis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 09:54:19 2027 GMT\n  hsts: null\ndomains:\n- domain: lovefengis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lovefengis-com/security/lovefengis-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Digital Marketing
- SEO
- Advertising
- Web Services
- Turkey
---
