---
api_specs:
- filename: wiseconn-alarms-api-openapi.yml
  format: yaml
  label: WiseConn Alarms API
  slug: wiseconn-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-alarms-api-openapi.yml
- filename: wiseconn-alerts-api-openapi.yml
  format: yaml
  label: WiseConn Alerts API
  slug: wiseconn-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-alerts-api-openapi.yml
- filename: wiseconn-data-api-openapi.yml
  format: yaml
  label: WiseConn Data API
  slug: wiseconn-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-data-api-openapi.yml
- filename: wiseconn-dga-api-openapi.yml
  format: yaml
  label: WiseConn DGA API
  slug: wiseconn-dga-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-dga-api-openapi.yml
- filename: wiseconn-farms-api-openapi.yml
  format: yaml
  label: WiseConn Farms API
  slug: wiseconn-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-farms-api-openapi.yml
- filename: wiseconn-flushing-api-openapi.yml
  format: yaml
  label: WiseConn Flushing API
  slug: wiseconn-flushing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-flushing-api-openapi.yml
- filename: wiseconn-hydraulics-api-openapi.yml
  format: yaml
  label: WiseConn Hydraulics API
  slug: wiseconn-hydraulics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-hydraulics-api-openapi.yml
- filename: wiseconn-irrigations-api-openapi.yml
  format: yaml
  label: WiseConn Irrigations API
  slug: wiseconn-irrigations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-irrigations-api-openapi.yml
- filename: wiseconn-measures-api-openapi.yml
  format: yaml
  label: WiseConn Measures API
  slug: wiseconn-measures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-measures-api-openapi.yml
- filename: wiseconn-nodes-api-openapi.yml
  format: yaml
  label: WiseConn Nodes API
  slug: wiseconn-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-nodes-api-openapi.yml
- filename: wiseconn-pump-systems-api-openapi.yml
  format: yaml
  label: WiseConn Pump Systems API
  slug: wiseconn-pump-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-pump-systems-api-openapi.yml
- filename: wiseconn-stations-api-openapi.yml
  format: yaml
  label: WiseConn Stations API
  slug: wiseconn-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-stations-api-openapi.yml
- filename: wiseconn-zones-api-openapi.yml
  format: yaml
  label: WiseConn Zones API
  slug: wiseconn-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiseconn/openapi/wiseconn-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wiseconn.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 02:07:38 2027 GMT
  host: wiseconn.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WiseConn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WiseConn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WiseConn
provider_slug: wiseconn
slug: wiseconn-domain-security
source_filename: wiseconn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wiseconn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:07:38 2027 GMT\n  hsts: false\ndomains:\n- domain: wiseconn.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wiseconn/security/wiseconn-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Agriculture
- Irrigation
- IoT
- Water Management
- Precision Agriculture
---
