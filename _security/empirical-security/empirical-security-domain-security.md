---
api_specs:
- filename: empirical-security-cve-groups-api-openapi.yml
  format: yaml
  label: Empirical Security CVE Groups API
  slug: empirical-security-cve-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empirical-security/openapi/empirical-security-cve-groups-api-openapi.yml
- filename: empirical-security-search-api-openapi.yml
  format: yaml
  label: Empirical Security Search API
  slug: empirical-security-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empirical-security/openapi/empirical-security-search-api-openapi.yml
- filename: empirical-security-cves-api-openapi.yml
  format: yaml
  label: Empirical Security CV Es API
  slug: empirical-security-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empirical-security/openapi/empirical-security-cves-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: empiricalsecurity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 03:30:37 2027 GMT
  host: www.empiricalsecurity.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 07:34:58 2027 GMT
  host: docs.empiricalsecurity.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 01:05:12 2027 GMT
  host: app.empiricalsecurity.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Empirical Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Empirical Security, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Empirical Security
provider_slug: empirical-security
slug: empirical-security-domain-security
source_filename: empirical-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.empiricalsecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 03:30:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.empiricalsecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.empiricalsecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 01:05:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: empiricalsecurity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n \
  \   checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/empirical-security/security/empirical-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Cybersecurity
- Vulnerability Management
- Vulnerability Prioritization
- CVE
- EPSS
- Exploit Prediction
- Threat Intelligence
---
