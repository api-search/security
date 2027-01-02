---
api_specs:
- filename: veritas-infoscale-alerts-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Alerts API
  slug: veritas-infoscale-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-alerts-api-openapi.yml
- filename: veritas-infoscale-clusters-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Clusters API
  slug: veritas-infoscale-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-clusters-api-openapi.yml
- filename: veritas-infoscale-disk-groups-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Disk Groups API
  slug: veritas-infoscale-disk-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-disk-groups-api-openapi.yml
- filename: veritas-infoscale-disks-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Disks API
  slug: veritas-infoscale-disks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-disks-api-openapi.yml
- filename: veritas-infoscale-fencing-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Fencing API
  slug: veritas-infoscale-fencing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-fencing-api-openapi.yml
- filename: veritas-infoscale-jobs-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Jobs API
  slug: veritas-infoscale-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-jobs-api-openapi.yml
- filename: veritas-infoscale-resources-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Resources API
  slug: veritas-infoscale-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-resources-api-openapi.yml
- filename: veritas-infoscale-service-groups-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Service Groups API
  slug: veritas-infoscale-service-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-service-groups-api-openapi.yml
- filename: veritas-infoscale-systems-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Systems API
  slug: veritas-infoscale-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-systems-api-openapi.yml
- filename: veritas-infoscale-volumes-api-openapi.yml
  format: yaml
  label: Veritas InfoScale Volumes API
  slug: veritas-infoscale-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-infoscale/openapi/veritas-infoscale-volumes-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: veritas.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - google
  - webex
hosts:
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: veritas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: my.veritas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: www.veritas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Veritas InfoScale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veritas InfoScale, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Veritas InfoScale
provider_slug: veritas-infoscale
slug: veritas-infoscale-domain-security
source_filename: veritas-infoscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veritas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\n- host: my.veritas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\n- host: www.veritas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: veritas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veritas-infoscale/security/veritas-infoscale-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Clustering
- Data Management
- Disaster Recovery
- High Availability
- Storage Management
- Virtualization
---
