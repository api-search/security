---
api_specs:
- filename: foundationscounselingllc-com-availability-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Availability API
  slug: foundationscounselingllc-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-availability-api-openapi.yml
- filename: foundationscounselingllc-com-counselors-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Counselors API
  slug: foundationscounselingllc-com-counselors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-counselors-api-openapi.yml
- filename: foundationscounselingllc-com-fees-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Fees API
  slug: foundationscounselingllc-com-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-fees-api-openapi.yml
- filename: foundationscounselingllc-com-how-to-start-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC How To Start API
  slug: foundationscounselingllc-com-how-to-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-how-to-start-api-openapi.yml
- filename: foundationscounselingllc-com-library-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Library API
  slug: foundationscounselingllc-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-library-api-openapi.yml
- filename: foundationscounselingllc-com-locations-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Locations API
  slug: foundationscounselingllc-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-locations-api-openapi.yml
- filename: foundationscounselingllc-com-practice-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Practice API
  slug: foundationscounselingllc-com-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-practice-api-openapi.yml
- filename: foundationscounselingllc-com-services-api-openapi.yml
  format: yaml
  label: Foundations Counseling LLC Services API
  slug: foundationscounselingllc-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundationscounselingllc-com/openapi/foundationscounselingllc-com-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: foundationscounselingllc.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 00:20:11 2027 GMT
  host: foundationscounselingllc.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 03:54:39 2027 GMT
  host: mcp.foundationscounselingllc.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Foundations Counseling LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foundations Counseling LLC, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Foundations Counseling LLC
provider_slug: foundationscounselingllc-com
slug: foundationscounselingllc-com-domain-security
source_filename: foundationscounselingllc-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foundationscounselingllc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 00:20:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.foundationscounselingllc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 03:54:39 2027 GMT\n  hsts: false\ndomains:\n- domain: foundationscounselingllc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foundationscounselingllc-com/security/foundationscounselingllc-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Counseling
- Mental Health
- Therapy
- Colorado
- Healthcare
---
