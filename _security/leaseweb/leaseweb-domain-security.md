---
api_specs:
- filename: leaseweb-abuse-api-openapi.yml
  format: yaml
  label: Leaseweb Abuse API
  slug: leaseweb-abuse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseweb/openapi/leaseweb-abuse-api-openapi.yml
- filename: leaseweb-aggregationpack-api-openapi.yml
  format: yaml
  label: Leaseweb Aggregationpack API
  slug: leaseweb-aggregationpack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseweb/openapi/leaseweb-aggregationpack-api-openapi.yml
- filename: leaseweb-dedicatedserver-api-openapi.yml
  format: yaml
  label: Leaseweb Dedicatedserver API
  slug: leaseweb-dedicatedserver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseweb/openapi/leaseweb-dedicatedserver-api-openapi.yml
- filename: leaseweb-dns-api-openapi.yml
  format: yaml
  label: Leaseweb Dns API
  slug: leaseweb-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseweb/openapi/leaseweb-dns-api-openapi.yml
- filename: leaseweb-invoice-api-openapi.yml
  format: yaml
  label: Leaseweb Invoice API
  slug: leaseweb-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseweb/openapi/leaseweb-invoice-api-openapi.yml
- filename: leaseweb-ipmgmt-api-openapi.yml
  format: yaml
  label: Leaseweb Ipmgmt API
  slug: leaseweb-ipmgmt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseweb/openapi/leaseweb-ipmgmt-api-openapi.yml
- filename: leaseweb-networkequipment-api-openapi.yml
  format: yaml
  label: Leaseweb Networkequipment API
  slug: leaseweb-networkequipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseweb/openapi/leaseweb-networkequipment-api-openapi.yml
- filename: leaseweb-objectstorage-api-openapi.yml
  format: yaml
  label: Leaseweb Objectstorage API
  slug: leaseweb-objectstorage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseweb/openapi/leaseweb-objectstorage-api-openapi.yml
- filename: leaseweb-ordering-api-openapi.yml
  format: yaml
  label: Leaseweb Ordering API
  slug: leaseweb-ordering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseweb/openapi/leaseweb-ordering-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "trust-provider.com"
  - 0 issue "usertrust.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: leaseweb.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
  - google
hosts:
- cert_expires: Jan  8 23:59:59 2027 GMT
  host: www.leaseweb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: developer.leaseweb.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: api.leaseweb.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Leaseweb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leaseweb, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Leaseweb
provider_slug: leaseweb
slug: leaseweb-domain-security
source_filename: leaseweb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leaseweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 23:59:59 2027 GMT\n  hsts: null\n- host: developer.leaseweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.leaseweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: leaseweb.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"trust-provider.com\"\n  - 0 issue \"usertrust.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - google\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leaseweb/security/leaseweb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cloud
- Infrastructure-as-a-Service
- Bare Metal
- Dedicated Servers
- Object Storage
- DNS
- Hosting
---
