---
api_specs:
- filename: rdapapi-io-asn-api-openapi.yml
  format: yaml
  label: rdapapi-io ASN API
  slug: rdapapi-io-asn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rdapapi-io/openapi/rdapapi-io-asn-api-openapi.yml
- filename: rdapapi-io-domain-api-openapi.yml
  format: yaml
  label: rdapapi-io Domain API
  slug: rdapapi-io-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rdapapi-io/openapi/rdapapi-io-domain-api-openapi.yml
- filename: rdapapi-io-entity-api-openapi.yml
  format: yaml
  label: rdapapi-io Entity API
  slug: rdapapi-io-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rdapapi-io/openapi/rdapapi-io-entity-api-openapi.yml
- filename: rdapapi-io-health-api-openapi.yml
  format: yaml
  label: rdapapi-io Health API
  slug: rdapapi-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rdapapi-io/openapi/rdapapi-io-health-api-openapi.yml
- filename: rdapapi-io-ip-api-openapi.yml
  format: yaml
  label: rdapapi-io IP API
  slug: rdapapi-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rdapapi-io/openapi/rdapapi-io-ip-api-openapi.yml
- filename: rdapapi-io-nameserver-api-openapi.yml
  format: yaml
  label: rdapapi-io Nameserver API
  slug: rdapapi-io-nameserver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rdapapi-io/openapi/rdapapi-io-nameserver-api-openapi.yml
- filename: rdapapi-io-tlds-api-openapi.yml
  format: yaml
  label: rdapapi-io TLDs API
  slug: rdapapi-io-tlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rdapapi-io/openapi/rdapapi-io-tlds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rdapapi.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar 13 21:22:21 2027 GMT
  host: rdapapi.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: rdapapi-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for rdapapi-io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: rdapapi-io
provider_slug: rdapapi-io
slug: rdapapi-io-domain-security
source_filename: rdapapi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rdapapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 21:22:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rdapapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rdapapi-io/security/rdapapi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- RDAP
- Domain
- WHOIS
---
