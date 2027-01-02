---
api_specs:
- filename: siteimprove-a11ynextgen-api-openapi.yml
  format: yaml
  label: Siteimprove A11 Y Next Gen API
  slug: siteimprove-a11ynextgen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-a11ynextgen-api-openapi.yml
- filename: siteimprove-accessibility-api-openapi.yml
  format: yaml
  label: Siteimprove Accessibility API
  slug: siteimprove-accessibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-accessibility-api-openapi.yml
- filename: siteimprove-analytics-api-openapi.yml
  format: yaml
  label: Siteimprove Analytics API
  slug: siteimprove-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-analytics-api-openapi.yml
- filename: siteimprove-content-api-openapi.yml
  format: yaml
  label: Siteimprove Content API
  slug: siteimprove-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-content-api-openapi.yml
- filename: siteimprove-gdpr-api-openapi.yml
  format: yaml
  label: Siteimprove GDPR API
  slug: siteimprove-gdpr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-gdpr-api-openapi.yml
- filename: siteimprove-general-api-openapi.yml
  format: yaml
  label: Siteimprove General API
  slug: siteimprove-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-general-api-openapi.yml
- filename: siteimprove-integrations-api-openapi.yml
  format: yaml
  label: Siteimprove Integrations API
  slug: siteimprove-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-integrations-api-openapi.yml
- filename: siteimprove-policy-api-openapi.yml
  format: yaml
  label: Siteimprove Policy API
  slug: siteimprove-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-policy-api-openapi.yml
- filename: siteimprove-quality-assurance-api-openapi.yml
  format: yaml
  label: Siteimprove Quality Assurance API
  slug: siteimprove-quality-assurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-quality-assurance-api-openapi.yml
- filename: siteimprove-seo-api-openapi.yml
  format: yaml
  label: Siteimprove SEO API
  slug: siteimprove-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-seo-api-openapi.yml
- filename: siteimprove-seov2-api-openapi.yml
  format: yaml
  label: Siteimprove Seo V2 API
  slug: siteimprove-seov2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteimprove/openapi/siteimprove-seov2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "rapidssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: siteimprove.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - slack
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: siteimprove.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 10:17:36 2027 GMT
  host: developer.siteimprove.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 10:17:36 2027 GMT
  host: api.siteimprove.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Siteimprove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siteimprove, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Siteimprove
provider_slug: siteimprove
slug: siteimprove-domain-security
source_filename: siteimprove-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siteimprove.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.siteimprove.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:17:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.siteimprove.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:17:36 2027 GMT\n  hsts: null\ndomains:\n- domain: siteimprove.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"rapidssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n\
  \  - docusign\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siteimprove/security/siteimprove-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SEO
- Accessibility
- Analytics
- Content Strategy
---
