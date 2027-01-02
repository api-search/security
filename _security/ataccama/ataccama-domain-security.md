---
api_specs:
- filename: ataccama-ataccama-api-api-openapi.yml
  format: yaml
  label: Ataccama Ataccama API
  slug: ataccama-ataccama-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ataccama/openapi/ataccama-ataccama-api-api-openapi.yml
- filename: ataccama-catalog-api-openapi.yml
  format: yaml
  label: Ataccama Catalog API
  slug: ataccama-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ataccama/openapi/ataccama-catalog-api-openapi.yml
- filename: ataccama-data-quality-api-openapi.yml
  format: yaml
  label: Ataccama Data Quality API
  slug: ataccama-data-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ataccama/openapi/ataccama-data-quality-api-openapi.yml
- filename: ataccama-reference-data-api-openapi.yml
  format: yaml
  label: Ataccama Reference Data API
  slug: ataccama-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ataccama/openapi/ataccama-reference-data-api-openapi.yml
- filename: ataccama-rest-api-openapi.yml
  format: yaml
  label: Ataccama Rest API
  slug: ataccama-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ataccama/openapi/ataccama-rest-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:it@ataccama.com"
  - 0 issue "amazon.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ataccama.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Jun 28 00:59:47 2027 GMT
  host: www.ataccama.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: docs.ataccama.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ataccama Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ataccama, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ataccama
provider_slug: ataccama
slug: ataccama-domain-security
source_filename: ataccama-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ataccama.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 00:59:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ataccama.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ataccama.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:it@ataccama.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ataccama/security/ataccama-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Quality
- Data Governance
- Artificial Intelligence
- Enterprise
- Platform
---
