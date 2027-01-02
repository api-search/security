---
api_specs:
- filename: liberty-global-maintainer-api-openapi.yml
  format: yaml
  label: Liberty Global Maintainer API
  slug: liberty-global-maintainer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liberty-global/openapi/liberty-global-maintainer-api-openapi.yml
- filename: liberty-global-stb-api-openapi.yml
  format: yaml
  label: Liberty Global STB API
  slug: liberty-global-stb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liberty-global/openapi/liberty-global-stb-api-openapi.yml
- filename: liberty-global-applications-api-openapi.yml
  format: yaml
  label: Liberty Global Applications API
  slug: liberty-global-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liberty-global/openapi/liberty-global-applications-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issue "pki.goog"
  - 0 issue "amazonaws.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: libertyglobal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Mar 27 12:42:18 2027 GMT
  host: www.libertyglobal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Liberty Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Liberty Global, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Liberty Global
provider_slug: liberty-global
slug: liberty-global-domain-security
source_filename: liberty-global-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.libertyglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 12:42:18 2027 GMT\n  hsts: false\ndomains:\n- domain: libertyglobal.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/liberty-global/security/liberty-global-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Telecommunications
- United Kingdom
- Broadband
- Fixed Broadband
- Mobile Network Operator
- Network APIs
- CAMARA
- Open Gateway
- 5G
- Europe
- Set-Top Box
- RDK
---
