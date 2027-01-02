---
api_specs:
- filename: mobileboost-audit-api-openapi.yml
  format: yaml
  label: MobileBoost Audit API
  slug: mobileboost-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-audit-api-openapi.yml
- filename: mobileboost-builds-api-openapi.yml
  format: yaml
  label: MobileBoost Builds API
  slug: mobileboost-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-builds-api-openapi.yml
- filename: mobileboost-runs-api-openapi.yml
  format: yaml
  label: MobileBoost Runs API
  slug: mobileboost-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-runs-api-openapi.yml
- filename: mobileboost-settings-api-openapi.yml
  format: yaml
  label: MobileBoost Settings API
  slug: mobileboost-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-settings-api-openapi.yml
- filename: mobileboost-tests-api-openapi.yml
  format: yaml
  label: MobileBoost Tests API
  slug: mobileboost-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-tests-api-openapi.yml
- filename: mobileboost-uploadbuild-api-openapi.yml
  format: yaml
  label: MobileBoost Upload Build API
  slug: mobileboost-uploadbuild-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-uploadbuild-api-openapi.yml
- filename: mobileboost-usage-api-openapi.yml
  format: yaml
  label: MobileBoost Usage API
  slug: mobileboost-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobileboost/openapi/mobileboost-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mobileboost.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 16 04:37:35 2027 GMT
  host: www.mobileboost.io
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MobileBoost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MobileBoost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MobileBoost
provider_slug: mobileboost
slug: mobileboost-domain-security
source_filename: mobileboost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mobileboost.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:37:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: mobileboost.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mobileboost/security/mobileboost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Test Automation
- Mobile
- CI
- Software-as-a-Service
---
