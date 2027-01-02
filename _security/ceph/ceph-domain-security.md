---
api_specs:
- filename: ceph-auth-api-openapi.yml
  format: yaml
  label: Ceph Auth API
  slug: ceph-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceph/openapi/ceph-auth-api-openapi.yml
- filename: ceph-cluster-api-openapi.yml
  format: yaml
  label: Ceph Cluster API
  slug: ceph-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceph/openapi/ceph-cluster-api-openapi.yml
- filename: ceph-configuration-api-openapi.yml
  format: yaml
  label: Ceph Configuration API
  slug: ceph-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceph/openapi/ceph-configuration-api-openapi.yml
- filename: ceph-crush-api-openapi.yml
  format: yaml
  label: Ceph CRUSH API
  slug: ceph-crush-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceph/openapi/ceph-crush-api-openapi.yml
- filename: ceph-daemon-api-openapi.yml
  format: yaml
  label: Ceph Daemon API
  slug: ceph-daemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceph/openapi/ceph-daemon-api-openapi.yml
- filename: ceph-user-api-openapi.yml
  format: yaml
  label: Ceph User API
  slug: ceph-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceph/openapi/ceph-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:ceph-infra-admins@redhat.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ceph.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ceph.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 22:00:03 2027 GMT
  host: ceph.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 13:51:48 2027 GMT
  host: docs.ceph.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ceph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ceph, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ceph
provider_slug: ceph
slug: ceph-domain-security
source_filename: ceph-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ceph.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 22:00:03 2027 GMT\n  hsts: null\n- host: docs.ceph.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 13:51:48 2027 GMT\n  hsts: false\ndomains:\n- domain: ceph.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:ceph-infra-admins@redhat.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ceph.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\
  \ []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ceph/security/ceph-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Storage
- Distributed Storage
- Object Storage
- Block Storage
- File Storage
- Open Source
- Software-Defined Storage
---
