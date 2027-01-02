---
api_specs:
- filename: nextron-systems-info-api-openapi.yml
  format: yaml
  label: Nextron Systems Info API
  slug: nextron-systems-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextron-systems/openapi/nextron-systems-info-api-openapi.yml
- filename: nextron-systems-results-api-openapi.yml
  format: yaml
  label: Nextron Systems Results API
  slug: nextron-systems-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextron-systems/openapi/nextron-systems-results-api-openapi.yml
- filename: nextron-systems-scan-api-openapi.yml
  format: yaml
  label: Nextron Systems Scan API
  slug: nextron-systems-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextron-systems/openapi/nextron-systems-scan-api-openapi.yml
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
  domain: nextron-systems.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Jun 30 23:59:59 2027 GMT
  host: www.nextron-systems.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 16 23:59:59 2027 GMT
  host: analysis-cockpit-manual.nextron-systems.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 16 23:59:59 2027 GMT
  host: asgard-manual.nextron-systems.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nextron Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nextron Systems, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nextron Systems
provider_slug: nextron-systems
slug: nextron-systems-domain-security
source_filename: nextron-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nextron-systems.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: analysis-cockpit-manual.nextron-systems.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: null\n- host: asgard-manual.nextron-systems.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nextron-systems.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextron-systems/security/nextron-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- Forensics
- Compromise Assessment
- Threat Detection
- Malware Analysis
- Incident Response
---
