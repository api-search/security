---
api_specs:
- filename: growthzone-certifications-api-openapi.yml
  format: yaml
  label: GrowthZone Certifications API
  slug: growthzone-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthzone/openapi/growthzone-certifications-api-openapi.yml
- filename: growthzone-contacts-api-openapi.yml
  format: yaml
  label: GrowthZone Contacts API
  slug: growthzone-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthzone/openapi/growthzone-contacts-api-openapi.yml
- filename: growthzone-events-api-openapi.yml
  format: yaml
  label: GrowthZone Events API
  slug: growthzone-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthzone/openapi/growthzone-events-api-openapi.yml
- filename: growthzone-groups-directory-api-openapi.yml
  format: yaml
  label: GrowthZone Groups & Directory API
  slug: growthzone-groups-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthzone/openapi/growthzone-groups-directory-api-openapi.yml
- filename: growthzone-memberships-api-openapi.yml
  format: yaml
  label: GrowthZone Memberships API
  slug: growthzone-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthzone/openapi/growthzone-memberships-api-openapi.yml
- filename: growthzone-scheduled-billing-api-openapi.yml
  format: yaml
  label: GrowthZone Scheduled Billing API
  slug: growthzone-scheduled-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthzone/openapi/growthzone-scheduled-billing-api-openapi.yml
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
  domain: growthzone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: memberzone.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 04:42:49 2027 GMT
  host: www.growthzone.com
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
- cert_expires: Jan 28 13:56:55 2027 GMT
  host: integration.growthzone.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 19:29:25 2027 GMT
  host: app.memberzone.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GrowthZone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GrowthZone, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GrowthZone
provider_slug: growthzone
slug: growthzone-domain-security
source_filename: growthzone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.growthzone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:42:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: integration.growthzone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:56:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.memberzone.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 19:29:25 2027 GMT\n  hsts: null\ndomains:\n- domain: growthzone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: memberzone.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/growthzone/security/growthzone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Association Management
- AMS
- Membership Management
- Chambers of Commerce
- Chamber Master
- Member Directory
- Event
- Billing
---
