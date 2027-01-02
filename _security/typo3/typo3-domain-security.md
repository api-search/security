---
api_specs:
- filename: typo3-cache-api-openapi.yml
  format: yaml
  label: TYPO3 Cache API
  slug: typo3-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typo3/openapi/typo3-cache-api-openapi.yml
- filename: typo3-major-api-openapi.yml
  format: yaml
  label: TYPO3 Major API
  slug: typo3-major-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typo3/openapi/typo3-major-api-openapi.yml
- filename: typo3-release-api-openapi.yml
  format: yaml
  label: TYPO3 Release API
  slug: typo3-release-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typo3/openapi/typo3-release-api-openapi.yml
- filename: typo3-sitepackage-api-openapi.yml
  format: yaml
  label: TYPO3 Sitepackage API
  slug: typo3-sitepackage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typo3/openapi/typo3-sitepackage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:admin@typo3.org"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: typo3.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 16:18:37 2027 GMT
  host: typo3.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 10:33:44 2027 GMT
  host: docs.typo3.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: example.typo3.org
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TYPO3 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TYPO3, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TYPO3
provider_slug: typo3
slug: typo3-domain-security
source_filename: typo3-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: typo3.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 16:18:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.typo3.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 10:33:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: example.typo3.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: typo3.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:admin@typo3.org\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/typo3/security/typo3-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- CMS
- Content Management
- Enterprise
- PHP
- Headless
- JSON:API
- Open Source
- Headless CMS
---
