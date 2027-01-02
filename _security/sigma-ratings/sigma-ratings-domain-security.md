---
api_specs:
- filename: sigma-ratings-account-api-openapi.yml
  format: yaml
  label: Sigma360 Account API
  slug: sigma-ratings-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-ratings/openapi/sigma-ratings-account-api-openapi.yml
- filename: sigma-ratings-informational-api-openapi.yml
  format: yaml
  label: Sigma360 Informational API
  slug: sigma-ratings-informational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-ratings/openapi/sigma-ratings-informational-api-openapi.yml
- filename: sigma-ratings-monitoring-entity-creation-api-openapi.yml
  format: yaml
  label: 'Sigma360 Monitoring: Entity Creation API'
  slug: sigma-ratings-monitoring-entity-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-ratings/openapi/sigma-ratings-monitoring-entity-creation-api-openapi.yml
- filename: sigma-ratings-monitoring-entity-management-api-openapi.yml
  format: yaml
  label: 'Sigma360 Monitoring: Entity Management API'
  slug: sigma-ratings-monitoring-entity-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-ratings/openapi/sigma-ratings-monitoring-entity-management-api-openapi.yml
- filename: sigma-ratings-monitoring-history-api-openapi.yml
  format: yaml
  label: 'Sigma360 Monitoring: History API'
  slug: sigma-ratings-monitoring-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-ratings/openapi/sigma-ratings-monitoring-history-api-openapi.yml
- filename: sigma-ratings-one-off-screening-api-openapi.yml
  format: yaml
  label: Sigma360 One-Off Screening API
  slug: sigma-ratings-one-off-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-ratings/openapi/sigma-ratings-one-off-screening-api-openapi.yml
- filename: sigma-ratings-utilities-api-openapi.yml
  format: yaml
  label: Sigma360 Utilities API
  slug: sigma-ratings-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-ratings/openapi/sigma-ratings-utilities-api-openapi.yml
- filename: sigma-ratings-webhooks-api-openapi.yml
  format: yaml
  label: Sigma360 Webhooks API
  slug: sigma-ratings-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-ratings/openapi/sigma-ratings-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "zerossl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sigma360.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
hosts:
- cert_expires: May 17 23:59:59 2027 GMT
  host: www.sigma360.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 14:17:46 2027 GMT
  host: docs.sigma360.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: api.sigma360.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sigma360 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sigma360, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sigma360
provider_slug: sigma-ratings
slug: sigma-ratings-domain-security
source_filename: sigma-ratings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sigma360.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: false\n- host: docs.sigma360.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:17:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.sigma360.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sigma360.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"zerossl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sigma-ratings/security/sigma-ratings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compliance
- Financial Crime
- KYC
- AML
- Sanctions Screening
- Risk Intelligence
- RegTech
- Adverse Media
---
