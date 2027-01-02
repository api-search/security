---
api_specs:
- filename: acrcloud-audio-files-api-openapi.yml
  format: yaml
  label: ACRCloud Audio Files API
  slug: acrcloud-audio-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrcloud/openapi/acrcloud-audio-files-api-openapi.yml
- filename: acrcloud-broadcast-monitoring-api-openapi.yml
  format: yaml
  label: ACRCloud Broadcast Monitoring API
  slug: acrcloud-broadcast-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrcloud/openapi/acrcloud-broadcast-monitoring-api-openapi.yml
- filename: acrcloud-buckets-api-openapi.yml
  format: yaml
  label: ACRCloud Buckets API
  slug: acrcloud-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrcloud/openapi/acrcloud-buckets-api-openapi.yml
- filename: acrcloud-file-scanning-api-openapi.yml
  format: yaml
  label: ACRCloud File Scanning API
  slug: acrcloud-file-scanning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrcloud/openapi/acrcloud-file-scanning-api-openapi.yml
- filename: acrcloud-identification-api-openapi.yml
  format: yaml
  label: ACRCloud Identification API
  slug: acrcloud-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrcloud/openapi/acrcloud-identification-api-openapi.yml
- filename: acrcloud-metadata-api-openapi.yml
  format: yaml
  label: ACRCloud Metadata API
  slug: acrcloud-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acrcloud/openapi/acrcloud-metadata-api-openapi.yml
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
  domain: acrcloud.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 26 11:55:35 2027 GMT
  host: www.acrcloud.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 01:00:11 2027 GMT
  host: docs.acrcloud.com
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
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: identify-eu-west-1.acrcloud.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ACRCloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ACRCloud, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ACRCloud
provider_slug: acrcloud
slug: acrcloud-domain-security
source_filename: acrcloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acrcloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 11:55:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.acrcloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 01:00:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: identify-eu-west-1.acrcloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: acrcloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acrcloud/security/acrcloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Audio
- Music Recognition
- Audio Fingerprinting
- Broadcast Monitoring
- Metadata
- Music
---
