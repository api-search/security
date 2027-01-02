---
api_specs:
- filename: datia-instruments-api-openapi.yml
  format: yaml
  label: Datia Instruments API
  slug: datia-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datia/openapi/datia-instruments-api-openapi.yml
- filename: datia-portfolios-api-openapi.yml
  format: yaml
  label: Datia Portfolios API
  slug: datia-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datia/openapi/datia-portfolios-api-openapi.yml
- filename: datia-reports-api-openapi.yml
  format: yaml
  label: Datia Reports API
  slug: datia-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datia/openapi/datia-reports-api-openapi.yml
- filename: datia-sustainable-investments-api-openapi.yml
  format: yaml
  label: Datia Sustainable Investments API
  slug: datia-sustainable-investments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datia/openapi/datia-sustainable-investments-api-openapi.yml
- filename: datia-taxonomy-api-openapi.yml
  format: yaml
  label: Datia Taxonomy API
  slug: datia-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datia/openapi/datia-taxonomy-api-openapi.yml
- filename: datia-temperature-score-api-openapi.yml
  format: yaml
  label: Datia Temperature Score API
  slug: datia-temperature-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datia/openapi/datia-temperature-score-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: datia.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Mar 17 00:33:07 2027 GMT
  host: www.datia.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:51:46 2027 GMT
  host: docs.datia.app
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: eco.datia.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Datia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Datia
provider_slug: datia
slug: datia-domain-security
source_filename: datia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.datia.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 00:33:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.datia.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:51:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: eco.datia.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: datia.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datia/security/datia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sustainable Finance
- ESG
- Data Platform
- Finance
---
