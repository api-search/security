---
api_specs:
- filename: ptc-thingworx-websocket-asyncapi.yml
  format: yaml
  label: PTC ThingWorx WebSocket/AlwaysOn API
  slug: thingworx-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/ptc-thingworx/asyncapi/ptc-thingworx-websocket-asyncapi.yml
- filename: ptc-thingworx-datashapes-api-openapi.yml
  format: yaml
  label: ptc-thingworx DataShapes API
  slug: ptc-thingworx-datashapes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptc-thingworx/openapi/ptc-thingworx-datashapes-api-openapi.yml
- filename: ptc-thingworx-events-api-openapi.yml
  format: yaml
  label: ptc-thingworx Events API
  slug: ptc-thingworx-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptc-thingworx/openapi/ptc-thingworx-events-api-openapi.yml
- filename: ptc-thingworx-properties-api-openapi.yml
  format: yaml
  label: ptc-thingworx Properties API
  slug: ptc-thingworx-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptc-thingworx/openapi/ptc-thingworx-properties-api-openapi.yml
- filename: ptc-thingworx-things-api-openapi.yml
  format: yaml
  label: ptc-thingworx Things API
  slug: ptc-thingworx-things-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptc-thingworx/openapi/ptc-thingworx-things-api-openapi.yml
- filename: ptc-thingworx-thingtemplates-api-openapi.yml
  format: yaml
  label: ptc-thingworx ThingTemplates API
  slug: ptc-thingworx-thingtemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptc-thingworx/openapi/ptc-thingworx-thingtemplates-api-openapi.yml
- filename: ptc-thingworx-valuestreams-api-openapi.yml
  format: yaml
  label: ptc-thingworx ValueStreams API
  slug: ptc-thingworx-valuestreams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptc-thingworx/openapi/ptc-thingworx-valuestreams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issuewild "amazon.com"
  - 128 issuewild "identrust.com"
  - 128 issue "identrust.com"
  - 128 issuewild "digicert.com"
  - 128 issuewild "globalsign.com"
  - 128 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ptc.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
  - miro
  - postman
  - stripe
  - webex
hosts:
- host: docs.ptc.com
  https: false
  https_record:
    present: false
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: www.ptc.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PTC ThingWorx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PTC ThingWorx, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PTC ThingWorx
provider_slug: ptc-thingworx
slug: ptc-thingworx-domain-security
source_filename: ptc-thingworx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.ptc.com\n  https_record:\n    present: false\n  https: false\n- host: www.ptc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ptc.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"amazon.com\"\n  - 128 issuewild \"identrust.com\"\n  - 128 issue \"identrust.com\"\n  - 128 issuewild \"digicert.com\"\n  - 128 issuewild \"globalsign.com\"\n  - 128 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - postman\n  - stripe\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/ptc-thingworx/security/ptc-thingworx-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Manufacturing
- IoT
- WebSocket
- CAD
- Real-Time
---
