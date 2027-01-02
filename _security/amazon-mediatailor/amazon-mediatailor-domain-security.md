---
api_specs:
- filename: amazon-mediatailor-channel-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Channel API
  slug: amazon-mediatailor-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-channel-api-openapi.yml
- filename: amazon-mediatailor-channels-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Channels API
  slug: amazon-mediatailor-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-channels-api-openapi.yml
- filename: amazon-mediatailor-tags-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Tags API
  slug: amazon-mediatailor-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-tags-api-openapi.yml
- filename: amazon-mediatailor-alerts-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Alerts API
  slug: amazon-mediatailor-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-alerts-api-openapi.yml
- filename: amazon-mediatailor-function-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Mediatailor Function API
  slug: amazon-mediatailor-function-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-function-api-openapi.yml
- filename: amazon-mediatailor-configure-logs-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Configure Logs API
  slug: amazon-mediatailor-configure-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-configure-logs-api-openapi.yml
- filename: amazon-mediatailor-playback-configuration-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Playback Configuration API
  slug: amazon-mediatailor-playback-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-playback-configuration-api-openapi.yml
- filename: amazon-mediatailor-playback-configurations-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Playback Configurations API
  slug: amazon-mediatailor-playback-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-playback-configurations-api-openapi.yml
- filename: amazon-mediatailor-prefetch-schedule-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Prefetch Schedule API
  slug: amazon-mediatailor-prefetch-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-prefetch-schedule-api-openapi.yml
- filename: amazon-mediatailor-source-location-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Source Location API
  slug: amazon-mediatailor-source-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-source-location-api-openapi.yml
- filename: amazon-mediatailor-source-locations-api-openapi.yml
  format: yaml
  label: Amazon MediaTailor Source Locations API
  slug: amazon-mediatailor-source-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediatailor/openapi/amazon-mediatailor-source-locations-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Amazon MediaTailor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon MediaTailor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon MediaTailor
provider_slug: amazon-mediatailor
slug: amazon-mediatailor-domain-security
source_filename: amazon-mediatailor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-mediatailor/security/amazon-mediatailor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Broadcasting
- Media Processing
- Media
---
