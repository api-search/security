---
api_specs:
- filename: yoast-pages-api-openapi.yml
  format: yaml
  label: Yoast Pages API
  slug: yoast-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-pages-api-openapi.yml
- filename: yoast-posts-api-openapi.yml
  format: yaml
  label: Yoast Posts API
  slug: yoast-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-posts-api-openapi.yml
- filename: yoast-seo-head-api-openapi.yml
  format: yaml
  label: Yoast SEO Head API
  slug: yoast-seo-head-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-seo-head-api-openapi.yml
- filename: yoast-abilities-api-openapi.yml
  format: yaml
  label: Yoast SEO Abilities API
  slug: yoast-abilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-abilities-api-openapi.yml
- filename: yoast-provisioning-account-api-openapi.yml
  format: yaml
  label: Yoast Provisioning Account API
  slug: yoast-provisioning-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-provisioning-account-api-openapi.yml
- filename: yoast-provisioning-downloads-api-openapi.yml
  format: yaml
  label: Yoast Provisioning Downloads API
  slug: yoast-provisioning-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-provisioning-downloads-api-openapi.yml
- filename: yoast-provisioning-users-api-openapi.yml
  format: yaml
  label: Yoast Provisioning Users API
  slug: yoast-provisioning-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-provisioning-users-api-openapi.yml
- filename: yoast-schema-aggregator-api-openapi.yml
  format: yaml
  label: Yoast Schema Aggregator API
  slug: yoast-schema-aggregator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-schema-aggregator-api-openapi.yml
- filename: yoast-subscription-provisioning-api-openapi.yml
  format: yaml
  label: Yoast Subscription Provisioning API
  slug: yoast-subscription-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-subscription-provisioning-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: yoast.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 12 15:26:18 2027 GMT
  host: yoast.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 12:46:19 2027 GMT
  host: developer.yoast.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 11:08:06 2027 GMT
  host: my.yoast.com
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
name: Yoast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yoast, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Yoast
provider_slug: yoast
slug: yoast-domain-security
source_filename: yoast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yoast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:26:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.yoast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:46:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: my.yoast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:08:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: yoast.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yoast/security/yoast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- SEO
- WordPress
- Content Optimization
- Schema
- Metadata
- Structured Data
- Content Analysis
- Agent Readiness
- Plugins
---
