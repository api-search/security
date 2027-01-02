---
api_specs:
- filename: thingspeak-channels-api-openapi.yml
  format: yaml
  label: ThingSpeak Channels API
  slug: thingspeak-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thingspeak/openapi/thingspeak-channels-api-openapi.yml
- filename: thingspeak-update-api-openapi.yml
  format: yaml
  label: ThingSpeak Update API
  slug: thingspeak-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thingspeak/openapi/thingspeak-update-api-openapi.yml
- filename: thingspeak-mqtt-asyncapi.yml
  format: yaml
  label: ThingSpeak MQTT API
  slug: thingspeak-mqtt-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/thingspeak/asyncapi/thingspeak-mqtt-asyncapi.yml
- filename: thingspeak-channels-json-api-openapi.yml
  format: yaml
  label: ThingSpeak Channels.json API
  slug: thingspeak-channels-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thingspeak/openapi/thingspeak-channels-json-api-openapi.yml
- filename: thingspeak-talkbacks-api-openapi.yml
  format: yaml
  label: ThingSpeak Talkbacks API
  slug: thingspeak-talkbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thingspeak/openapi/thingspeak-talkbacks-api-openapi.yml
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
  domain: mathworks.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - google
  - miro
  - openai
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thingspeak.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: thingspeak.mathworks.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: www.mathworks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: api.thingspeak.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ThingSpeak Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThingSpeak, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ThingSpeak
provider_slug: thingspeak
slug: thingspeak-domain-security
source_filename: thingspeak-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thingspeak.mathworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.mathworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\n- host: api.thingspeak.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: mathworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - miro\n  - openai\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: thingspeak.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thingspeak/security/thingspeak-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IoT
- Analytics
- Time Series
- MQTT
- MATLAB
- Sensors
- Telemetry
- Real-Time
---
