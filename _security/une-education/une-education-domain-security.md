---
api_specs:
- filename: une-education-api-php-api-openapi.yml
  format: yaml
  label: une-education Api.php API
  slug: une-education-api-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/une-education/openapi/une-education-api-php-api-openapi.yml
- filename: une-education-calculate-duties-api-openapi.yml
  format: yaml
  label: une-education Calculate Duties API
  slug: une-education-calculate-duties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/une-education/openapi/une-education-calculate-duties-api-openapi.yml
- filename: une-education-restrictions-api-openapi.yml
  format: yaml
  label: une-education Restrictions API
  slug: une-education-restrictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/une-education/openapi/une-education-restrictions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: une.education
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 16 21:41:02 2027 GMT
  host: une.education
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 19:41:53 2027 GMT
  host: customs.une.education
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: une-education Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for une-education, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: une-education
provider_slug: une-education
slug: une-education-domain-security
source_filename: une-education-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: une.education\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 21:41:02 2027 GMT\n  hsts: false\n- host: customs.une.education\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:41:53 2027 GMT\n  hsts: false\ndomains:\n- domain: une.education\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/une-education/security/une-education-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Compliance
- Trade
- Automation
---
