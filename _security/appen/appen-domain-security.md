---
api_specs:
- filename: appen-download-api-openapi.yml
  format: yaml
  label: Appen Download API
  slug: appen-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appen/openapi/appen-download-api-openapi.yml
- filename: appen-internal-contributors-api-openapi.yml
  format: yaml
  label: Appen Internal Contributors API
  slug: appen-internal-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appen/openapi/appen-internal-contributors-api-openapi.yml
- filename: appen-jobs-api-openapi.yml
  format: yaml
  label: Appen Jobs API
  slug: appen-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appen/openapi/appen-jobs-api-openapi.yml
- filename: appen-projects-api-openapi.yml
  format: yaml
  label: Appen Projects API
  slug: appen-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appen/openapi/appen-projects-api-openapi.yml
- filename: appen-route-units-api-openapi.yml
  format: yaml
  label: Appen Route Units API
  slug: appen-route-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appen/openapi/appen-route-units-api-openapi.yml
- filename: appen-test-questions-api-openapi.yml
  format: yaml
  label: Appen Test Questions API
  slug: appen-test-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appen/openapi/appen-test-questions-api-openapi.yml
- filename: appen-upload-api-openapi.yml
  format: yaml
  label: Appen Upload API
  slug: appen-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appen/openapi/appen-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.appen.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appen.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - openai
  - slack
hosts:
- cert_expires: Feb  2 01:51:56 2027 GMT
  host: appen.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: developer.appen.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: api.appen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Appen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Appen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Appen
provider_slug: appen
slug: appen-domain-security
source_filename: appen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 01:51:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.appen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: false\n- host: api.appen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: appen.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.appen.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  -\
  \ docusign\n  - dropbox\n  - google\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appen/security/appen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Data
- Annotation
- Training Data
- Enterprise
---
