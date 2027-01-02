---
api_specs:
- filename: netapp-aggregates-api-openapi.yml
  format: yaml
  label: NetApp Aggregates API
  slug: netapp-aggregates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapp/openapi/netapp-aggregates-api-openapi.yml
- filename: netapp-cluster-api-openapi.yml
  format: yaml
  label: NetApp Cluster API
  slug: netapp-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapp/openapi/netapp-cluster-api-openapi.yml
- filename: netapp-network-api-openapi.yml
  format: yaml
  label: NetApp Network API
  slug: netapp-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapp/openapi/netapp-network-api-openapi.yml
- filename: netapp-snapshots-api-openapi.yml
  format: yaml
  label: NetApp Snapshots API
  slug: netapp-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapp/openapi/netapp-snapshots-api-openapi.yml
- filename: netapp-svms-api-openapi.yml
  format: yaml
  label: NetApp SVMs API
  slug: netapp-svms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapp/openapi/netapp-svms-api-openapi.yml
- filename: netapp-volumes-api-openapi.yml
  format: yaml
  label: NetApp Volumes API
  slug: netapp-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netapp/openapi/netapp-volumes-api-openapi.yml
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
  domain: netapp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - notion
- bimi: true
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: google.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: netapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: cloud.google.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: cloudvolumesgcp-api.netapp.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NetApp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NetApp, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NetApp
provider_slug: netapp
slug: netapp-domain-security
source_filename: netapp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: null\n- host: cloud.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cloudvolumesgcp-api.netapp.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: netapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: google.com\n  dnssec: false\n \
  \ dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netapp/security/netapp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- Data Management
- Hybrid Cloud
- Infrastructure
- Storage
- Fortune 500
---
