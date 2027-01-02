---
api_specs:
- filename: withings-answers-api-openapi.yml
  format: yaml
  label: Withings Answers API
  slug: withings-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-answers-api-openapi.yml
- filename: withings-device-api-openapi.yml
  format: yaml
  label: Withings Device API
  slug: withings-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-device-api-openapi.yml
- filename: withings-dropshipment-api-openapi.yml
  format: yaml
  label: Withings Dropshipment API
  slug: withings-dropshipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-dropshipment-api-openapi.yml
- filename: withings-heart-api-openapi.yml
  format: yaml
  label: Withings Heart API
  slug: withings-heart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-heart-api-openapi.yml
- filename: withings-measure-api-openapi.yml
  format: yaml
  label: Withings Measure API
  slug: withings-measure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-measure-api-openapi.yml
- filename: withings-notify-api-openapi.yml
  format: yaml
  label: Withings Notify API
  slug: withings-notify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-notify-api-openapi.yml
- filename: withings-nudge-api-openapi.yml
  format: yaml
  label: Withings Nudge API
  slug: withings-nudge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-nudge-api-openapi.yml
- filename: withings-nudgecampaign-api-openapi.yml
  format: yaml
  label: Withings Nudgecampaign API
  slug: withings-nudgecampaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-nudgecampaign-api-openapi.yml
- filename: withings-order-api-openapi.yml
  format: yaml
  label: Withings Order API
  slug: withings-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-order-api-openapi.yml
- filename: withings-signature-api-openapi.yml
  format: yaml
  label: Withings Signature API
  slug: withings-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-signature-api-openapi.yml
- filename: withings-sleep-api-openapi.yml
  format: yaml
  label: Withings Sleep API
  slug: withings-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-sleep-api-openapi.yml
- filename: withings-stetho-api-openapi.yml
  format: yaml
  label: Withings Stetho API
  slug: withings-stetho-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-stetho-api-openapi.yml
- filename: withings-survey-api-openapi.yml
  format: yaml
  label: Withings Survey API
  slug: withings-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-survey-api-openapi.yml
- filename: withings-user-api-openapi.yml
  format: yaml
  label: Withings User API
  slug: withings-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-user-api-openapi.yml
- filename: withings-oauth2-api-openapi.yml
  format: yaml
  label: Withings Oauth2 API
  slug: withings-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-oauth2-api-openapi.yml
- filename: withings-raw-data-api-openapi.yml
  format: yaml
  label: Withings Raw Data API
  slug: withings-raw-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withings/openapi/withings-raw-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: withings.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - globalsign
  - google
  - notion
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: withings.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: Feb 17 06:41:17 2027 GMT
  host: www.withings.com
  hsts: true
  hsts_max_age: 7889238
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
- cert_expires: Mar 15 07:27:48 2027 GMT
  host: developer.withings.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 07:27:48 2027 GMT
  host: wbsapi.withings.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Withings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Withings, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Withings
provider_slug: withings
slug: withings-domain-security
source_filename: withings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.withings.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 06:41:17 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: developer.withings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 07:27:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: wbsapi.withings.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 07:27:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: withings.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: withings.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/withings/security/withings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Wearables
- Connected Devices
- Body Composition
- Sleep Tracking
- Blood Pressure
- Activity Tracking
- Remote Patient Monitoring
- OAuth
- Webhook
- Wellness
- Authentication
---
