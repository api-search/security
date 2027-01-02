---
api_specs:
- filename: uploadcare-add-ons-api-openapi.yml
  format: yaml
  label: Uploadcare Add-Ons API
  slug: uploadcare-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploadcare/openapi/uploadcare-add-ons-api-openapi.yml
- filename: uploadcare-conversion-api-openapi.yml
  format: yaml
  label: Uploadcare Conversion API
  slug: uploadcare-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploadcare/openapi/uploadcare-conversion-api-openapi.yml
- filename: uploadcare-file-api-openapi.yml
  format: yaml
  label: Uploadcare File API
  slug: uploadcare-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploadcare/openapi/uploadcare-file-api-openapi.yml
- filename: uploadcare-file-information-api-openapi.yml
  format: yaml
  label: Uploadcare File information API
  slug: uploadcare-file-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploadcare/openapi/uploadcare-file-information-api-openapi.yml
- filename: uploadcare-file-metadata-api-openapi.yml
  format: yaml
  label: Uploadcare File metadata API
  slug: uploadcare-file-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploadcare/openapi/uploadcare-file-metadata-api-openapi.yml
- filename: uploadcare-file-names-api-openapi.yml
  format: yaml
  label: Uploadcare File names API
  slug: uploadcare-file-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploadcare/openapi/uploadcare-file-names-api-openapi.yml
- filename: uploadcare-group-api-openapi.yml
  format: yaml
  label: Uploadcare Group API
  slug: uploadcare-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploadcare/openapi/uploadcare-group-api-openapi.yml
- filename: uploadcare-project-api-openapi.yml
  format: yaml
  label: Uploadcare Project API
  slug: uploadcare-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploadcare/openapi/uploadcare-project-api-openapi.yml
- filename: uploadcare-webhook-api-openapi.yml
  format: yaml
  label: Uploadcare Webhook API
  slug: uploadcare-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uploadcare/openapi/uploadcare-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uploadcare.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - notion
  - openai
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "certainly.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ucarecdn.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: uploadcare.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: api.uploadcare.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 14 02:23:10 2027 GMT
  host: ucarecdn.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Uploadcare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uploadcare, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Uploadcare
provider_slug: uploadcare
slug: uploadcare-domain-security
source_filename: uploadcare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uploadcare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: false\n- host: api.uploadcare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: null\n- host: ucarecdn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 02:23:10 2027 GMT\n  hsts: false\ndomains:\n- domain: uploadcare.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ucarecdn.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uploadcare/security/uploadcare-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- File Upload
- File Management
- CDN
- Image Transformation
- Document Conversion
- Video Encoding
- Malware Scanning
- Storage
- Webhook
---
