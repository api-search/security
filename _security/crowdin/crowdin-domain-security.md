---
api_specs:
- filename: crowdin-files-api-openapi.yml
  format: yaml
  label: Crowdin Files API
  slug: crowdin-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdin/openapi/crowdin-files-api-openapi.yml
- filename: crowdin-glossaries-api-openapi.yml
  format: yaml
  label: Crowdin Glossaries API
  slug: crowdin-glossaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdin/openapi/crowdin-glossaries-api-openapi.yml
- filename: crowdin-projects-api-openapi.yml
  format: yaml
  label: Crowdin Projects API
  slug: crowdin-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdin/openapi/crowdin-projects-api-openapi.yml
- filename: crowdin-screenshots-api-openapi.yml
  format: yaml
  label: Crowdin Screenshots API
  slug: crowdin-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdin/openapi/crowdin-screenshots-api-openapi.yml
- filename: crowdin-sourcestrings-api-openapi.yml
  format: yaml
  label: Crowdin SourceStrings API
  slug: crowdin-sourcestrings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdin/openapi/crowdin-sourcestrings-api-openapi.yml
- filename: crowdin-stringtranslations-api-openapi.yml
  format: yaml
  label: Crowdin StringTranslations API
  slug: crowdin-stringtranslations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdin/openapi/crowdin-stringtranslations-api-openapi.yml
- filename: crowdin-webhooks-api-openapi.yml
  format: yaml
  label: Crowdin Webhooks API
  slug: crowdin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crowdin/openapi/crowdin-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 iodef "mailto:support@crowdin.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crowdin.com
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
  - google
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: crowdin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 04:18:06 2027 GMT
  host: support.crowdin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: api.crowdin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Crowdin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crowdin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Crowdin
provider_slug: crowdin
slug: crowdin-domain-security
source_filename: crowdin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crowdin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.crowdin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:18:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.crowdin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: crowdin.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"mailto:support@crowdin.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - atlassian\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crowdin/security/crowdin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Localization
- Translation
- TMS
- REST
- GraphQL
- Developer Tools
- Enterprise
---
