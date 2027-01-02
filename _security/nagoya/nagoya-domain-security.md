---
api_specs:
- filename: nagoya-activities-api-openapi.yml
  format: yaml
  label: Nagoya University Activities API
  slug: nagoya-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-activities-api-openapi.yml
- filename: nagoya-client-prefixes-api-openapi.yml
  format: yaml
  label: Nagoya University Client Prefixes API
  slug: nagoya-client-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-client-prefixes-api-openapi.yml
- filename: nagoya-clients-api-openapi.yml
  format: yaml
  label: Nagoya University Clients API
  slug: nagoya-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-clients-api-openapi.yml
- filename: nagoya-credentials-api-openapi.yml
  format: yaml
  label: Nagoya University Credentials API
  slug: nagoya-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-credentials-api-openapi.yml
- filename: nagoya-doi-api-openapi.yml
  format: yaml
  label: Nagoya University Doi API
  slug: nagoya-doi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-doi-api-openapi.yml
- filename: nagoya-dois-api-openapi.yml
  format: yaml
  label: Nagoya University Dois API
  slug: nagoya-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-dois-api-openapi.yml
- filename: nagoya-events-api-openapi.yml
  format: yaml
  label: Nagoya University Events API
  slug: nagoya-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-events-api-openapi.yml
- filename: nagoya-heartbeat-api-openapi.yml
  format: yaml
  label: Nagoya University Heartbeat API
  slug: nagoya-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-heartbeat-api-openapi.yml
- filename: nagoya-media-api-openapi.yml
  format: yaml
  label: Nagoya University Media API
  slug: nagoya-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-media-api-openapi.yml
- filename: nagoya-metadata-api-openapi.yml
  format: yaml
  label: Nagoya University Metadata API
  slug: nagoya-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-metadata-api-openapi.yml
- filename: nagoya-prefixes-api-openapi.yml
  format: yaml
  label: Nagoya University Prefixes API
  slug: nagoya-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-prefixes-api-openapi.yml
- filename: nagoya-provider-prefixes-api-openapi.yml
  format: yaml
  label: Nagoya University Provider Prefixes API
  slug: nagoya-provider-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-provider-prefixes-api-openapi.yml
- filename: nagoya-providers-api-openapi.yml
  format: yaml
  label: Nagoya University Providers API
  slug: nagoya-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-providers-api-openapi.yml
- filename: nagoya-reports-api-openapi.yml
  format: yaml
  label: Nagoya University Reports API
  slug: nagoya-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-reports-api-openapi.yml
- filename: nagoya-repositories-api-openapi.yml
  format: yaml
  label: Nagoya University Repositories API
  slug: nagoya-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-repositories-api-openapi.yml
- filename: nagoya-usage-tracker-api-openapi.yml
  format: yaml
  label: Nagoya University Usage Tracker API
  slug: nagoya-usage-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nagoya/openapi/nagoya-usage-tracker-api-openapi.yml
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
  domain: nagoya-u.ac.jp
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 05:47:12 2027 GMT
  host: en.nagoya-u.ac.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 12:24:09 2027 GMT
  host: icts.nagoya-u.ac.jp
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 07:01:28 2027 GMT
  host: shib.nagoya-u.ac.jp
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nagoya University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nagoya University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nagoya University
provider_slug: nagoya
slug: nagoya-domain-security
source_filename: nagoya-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.nagoya-u.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 05:47:12 2027 GMT\n  hsts: false\n- host: icts.nagoya-u.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:24:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: shib.nagoya-u.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 30 07:01:28 2027 GMT\n  hsts: null\ndomains:\n- domain: nagoya-u.ac.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nagoya/security/nagoya-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Japan
- Designated National University
- Research
- Research Repository
- Open Access
- OAI-PMH
- Identity Federation
- Shibboleth
- Research Data
- Research Computing
---
