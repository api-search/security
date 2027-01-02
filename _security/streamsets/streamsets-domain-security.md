---
api_specs:
- filename: streamsets-alerts-api-openapi.yml
  format: yaml
  label: StreamSets Alerts API
  slug: streamsets-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-alerts-api-openapi.yml
- filename: streamsets-bannedemails-api-openapi.yml
  format: yaml
  label: StreamSets Banned Emails API
  slug: streamsets-bannedemails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-bannedemails-api-openapi.yml
- filename: streamsets-connection-api-openapi.yml
  format: yaml
  label: StreamSets Connection API
  slug: streamsets-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-connection-api-openapi.yml
- filename: streamsets-connections-api-openapi.yml
  format: yaml
  label: StreamSets Connections API
  slug: streamsets-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-connections-api-openapi.yml
- filename: streamsets-csp-api-openapi.yml
  format: yaml
  label: StreamSets Csp API
  slug: streamsets-csp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-csp-api-openapi.yml
- filename: streamsets-el-api-openapi.yml
  format: yaml
  label: StreamSets El API
  slug: streamsets-el-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-el-api-openapi.yml
- filename: streamsets-events-api-openapi.yml
  format: yaml
  label: StreamSets Events API
  slug: streamsets-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-events-api-openapi.yml
- filename: streamsets-eventsubs-api-openapi.yml
  format: yaml
  label: StreamSets Eventsubs API
  slug: streamsets-eventsubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-eventsubs-api-openapi.yml
- filename: streamsets-externalactions-api-openapi.yml
  format: yaml
  label: StreamSets External Actions API
  slug: streamsets-externalactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-externalactions-api-openapi.yml
- filename: streamsets-jobrunner-api-openapi.yml
  format: yaml
  label: StreamSets Job Runner API
  slug: streamsets-jobrunner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-jobrunner-api-openapi.yml
- filename: streamsets-legacy-api-openapi.yml
  format: yaml
  label: StreamSets Legacy API
  slug: streamsets-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-legacy-api-openapi.yml
- filename: streamsets-messaging-api-openapi.yml
  format: yaml
  label: StreamSets Messaging API
  slug: streamsets-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-messaging-api-openapi.yml
- filename: streamsets-pipelinestore-api-openapi.yml
  format: yaml
  label: StreamSets Pipeline Store API
  slug: streamsets-pipelinestore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-pipelinestore-api-openapi.yml
- filename: streamsets-scheduler-api-openapi.yml
  format: yaml
  label: StreamSets Scheduler API
  slug: streamsets-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-scheduler-api-openapi.yml
- filename: streamsets-security-api-openapi.yml
  format: yaml
  label: StreamSets Security API
  slug: streamsets-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-security-api-openapi.yml
- filename: streamsets-sequencing-api-openapi.yml
  format: yaml
  label: StreamSets Sequencing API
  slug: streamsets-sequencing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-sequencing-api-openapi.yml
- filename: streamsets-sla-api-openapi.yml
  format: yaml
  label: StreamSets Sla API
  slug: streamsets-sla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-sla-api-openapi.yml
- filename: streamsets-topologies-api-openapi.yml
  format: yaml
  label: StreamSets Topologies API
  slug: streamsets-topologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-topologies-api-openapi.yml
- filename: streamsets-time-series-api-openapi.yml
  format: yaml
  label: StreamSets Time Series API
  slug: streamsets-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-time-series-api-openapi.yml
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
  domain: ibm.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - github
  - google
  - microsoft
- bimi: true
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "identrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: streamsets.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jun 27 23:59:59 2027 GMT
  host: www.ibm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 07:24:56 2027 GMT
  host: na01.hub.streamsets.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StreamSets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StreamSets, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StreamSets
provider_slug: streamsets
slug: streamsets-domain-security
source_filename: streamsets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ibm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: na01.hub.streamsets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:24:56 2027 GMT\n  hsts: false\ndomains:\n- domain: ibm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - github\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: streamsets.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\
  \n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"identrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streamsets/security/streamsets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Integration
- DataOps
- Data Pipeline
- ETL
- Streaming Data
- Change Data Capture
- Data Engineering
---
