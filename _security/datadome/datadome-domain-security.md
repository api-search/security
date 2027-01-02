---
api_specs:
- filename: datadome-account-api-openapi.yml
  format: yaml
  label: DataDome Account API
  slug: datadome-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadome/openapi/datadome-account-api-openapi.yml
- filename: datadome-accountprotect-api-openapi.yml
  format: yaml
  label: DataDome AccountProtect API
  slug: datadome-accountprotect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadome/openapi/datadome-accountprotect-api-openapi.yml
- filename: datadome-endpoints-api-openapi.yml
  format: yaml
  label: DataDome Endpoints API
  slug: datadome-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadome/openapi/datadome-endpoints-api-openapi.yml
- filename: datadome-priorities-api-openapi.yml
  format: yaml
  label: DataDome Priorities API
  slug: datadome-priorities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadome/openapi/datadome-priorities-api-openapi.yml
- filename: datadome-templates-api-openapi.yml
  format: yaml
  label: DataDome Templates API
  slug: datadome-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadome/openapi/datadome-templates-api-openapi.yml
- filename: datadome-trustedproxies-api-openapi.yml
  format: yaml
  label: DataDome TrustedProxies API
  slug: datadome-trustedproxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadome/openapi/datadome-trustedproxies-api-openapi.yml
- filename: datadome-verifiedmodels-api-openapi.yml
  format: yaml
  label: DataDome VerifiedModels API
  slug: datadome-verifiedmodels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadome/openapi/datadome-verifiedmodels-api-openapi.yml
- filename: datadome-custom-rules-api-openapi.yml
  format: yaml
  label: DataDome Custom Rules API
  slug: datadome-custom-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datadome/openapi/datadome-custom-rules-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: datadome.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: datadome.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 04:45:02 2027 GMT
  host: docs.datadome.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  3 20:34:05 2027 GMT
  host: js.datadome.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DataDome Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataDome, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DataDome
provider_slug: datadome
slug: datadome-domain-security
source_filename: datadome-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datadome.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.datadome.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 04:45:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: js.datadome.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 20:34:05 2027 GMT\n  hsts: null\ndomains:\n- domain: datadome.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild\
  \ \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datadome/security/datadome-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Bot Mitigation
- Fraud Prevention
- Account Protection
- Ad Fraud
- DDoS
- Real-Time
- Edge Security
- Application Security
- Agentic Trust
---
