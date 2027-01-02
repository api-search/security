---
api_specs:
- filename: openmeter-billing-api-openapi.yml
  format: yaml
  label: OpenMeter Billing API
  slug: openmeter-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-billing-api-openapi.yml
- filename: openmeter-customers-api-openapi.yml
  format: yaml
  label: OpenMeter Customers API
  slug: openmeter-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-customers-api-openapi.yml
- filename: openmeter-entitlements-api-openapi.yml
  format: yaml
  label: OpenMeter Entitlements API
  slug: openmeter-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-entitlements-api-openapi.yml
- filename: openmeter-events-api-openapi.yml
  format: yaml
  label: OpenMeter Events API
  slug: openmeter-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-events-api-openapi.yml
- filename: openmeter-features-api-openapi.yml
  format: yaml
  label: OpenMeter Features API
  slug: openmeter-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-features-api-openapi.yml
- filename: openmeter-grants-api-openapi.yml
  format: yaml
  label: OpenMeter Grants API
  slug: openmeter-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-grants-api-openapi.yml
- filename: openmeter-meters-api-openapi.yml
  format: yaml
  label: OpenMeter Meters API
  slug: openmeter-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-meters-api-openapi.yml
- filename: openmeter-notifications-api-openapi.yml
  format: yaml
  label: OpenMeter Notifications API
  slug: openmeter-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-notifications-api-openapi.yml
- filename: openmeter-plans-api-openapi.yml
  format: yaml
  label: OpenMeter Plans API
  slug: openmeter-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-plans-api-openapi.yml
- filename: openmeter-subjects-api-openapi.yml
  format: yaml
  label: OpenMeter Subjects API
  slug: openmeter-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmeter/openapi/openmeter-subjects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: openmeter.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - slack
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openmeter.cloud
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 08:51:00 2027 GMT
  host: openmeter.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 07:27:03 2027 GMT
  host: openmeter.cloud
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenMeter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenMeter, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: OpenMeter
provider_slug: openmeter
slug: openmeter-domain-security
source_filename: openmeter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openmeter.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:51:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: openmeter.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:27:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openmeter.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openmeter.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openmeter/security/openmeter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Usage Metering
- Billing
- Entitlements
- CloudEvents
- Open Source
- Artificial Intelligence
- Usage-Based Billing
---
