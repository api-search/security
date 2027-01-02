---
api_specs:
- filename: amobee-env-vars-test-controller-api-openapi.yml
  format: yaml
  label: Amobee Env Vars Test Controller API
  slug: amobee-env-vars-test-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amobee/openapi/amobee-env-vars-test-controller-api-openapi.yml
- filename: amobee-gateway-swagger-controller-api-openapi.yml
  format: yaml
  label: Amobee Gateway Swagger Controller API
  slug: amobee-gateway-swagger-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amobee/openapi/amobee-gateway-swagger-controller-api-openapi.yml
- filename: amobee-health-check-api-openapi.yml
  format: yaml
  label: Amobee Health Check API
  slug: amobee-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amobee/openapi/amobee-health-check-api-openapi.yml
- filename: amobee-ip-controller-api-openapi.yml
  format: yaml
  label: Amobee Ip Controller API
  slug: amobee-ip-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amobee/openapi/amobee-ip-controller-api-openapi.yml
- filename: amobee-tcf-disclosure-controller-api-openapi.yml
  format: yaml
  label: Amobee Tcf Disclosure Controller API
  slug: amobee-tcf-disclosure-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amobee/openapi/amobee-tcf-disclosure-controller-api-openapi.yml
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
  domain: amobee.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - facebook
hosts:
- cert_expires: Feb 14 09:58:44 2027 GMT
  host: www.amobee.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb  7 17:22:08 2027 GMT
  host: services.amobee.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amobee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amobee, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Amobee
provider_slug: amobee
slug: amobee-domain-security
source_filename: amobee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.amobee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:58:44 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: services.amobee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:22:08 2027 GMT\n  hsts: null\ndomains:\n- domain: amobee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - facebook\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amobee/security/amobee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Advertising
- DSP
- Programmatic
- Campaign Management
- Audience Targeting
- Data Management Platform
- AdTech
- Samsung Ads
---
