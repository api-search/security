---
api_specs:
- filename: dynv6-net-records-api-openapi.yml
  format: yaml
  label: dynv6 Records API
  slug: dynv6-net-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynv6-net/openapi/dynv6-net-records-api-openapi.yml
- filename: dynv6-net-zones-api-openapi.yml
  format: yaml
  label: dynv6 Zones API
  slug: dynv6-net-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynv6-net/openapi/dynv6-net-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  domain: dynv6.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 18 07:28:33 2027 GMT
  host: dynv6.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: dynv6 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dynv6, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: dynv6
provider_slug: dynv6-net
slug: dynv6-net-domain-security
source_filename: dynv6-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dynv6.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 07:28:33 2027 GMT\n  hsts: null\ndomains:\n- domain: dynv6.net\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dynv6-net/security/dynv6-net-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- DNS
- Dynamic DNS
- IPv6
- Networking
- Domains
- Infrastructure
---
