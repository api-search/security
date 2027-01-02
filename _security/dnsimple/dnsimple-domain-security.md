---
api_specs:
- filename: dnsimple-accounts-api-openapi.yml
  format: yaml
  label: DNSimple Accounts API
  slug: dnsimple-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsimple/openapi/dnsimple-accounts-api-openapi.yml
- filename: dnsimple-certificates-api-openapi.yml
  format: yaml
  label: DNSimple Certificates API
  slug: dnsimple-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsimple/openapi/dnsimple-certificates-api-openapi.yml
- filename: dnsimple-contacts-api-openapi.yml
  format: yaml
  label: DNSimple Contacts API
  slug: dnsimple-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsimple/openapi/dnsimple-contacts-api-openapi.yml
- filename: dnsimple-domains-api-openapi.yml
  format: yaml
  label: DNSimple Domains API
  slug: dnsimple-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsimple/openapi/dnsimple-domains-api-openapi.yml
- filename: dnsimple-webhooks-api-openapi.yml
  format: yaml
  label: DNSimple Webhooks API
  slug: dnsimple-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsimple/openapi/dnsimple-webhooks-api-openapi.yml
- filename: dnsimple-whoami-api-openapi.yml
  format: yaml
  label: DNSimple Whoami API
  slug: dnsimple-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsimple/openapi/dnsimple-whoami-api-openapi.yml
- filename: dnsimple-zones-api-openapi.yml
  format: yaml
  label: DNSimple Zones API
  slug: dnsimple-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsimple/openapi/dnsimple-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:ops@dnsimple.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dnsimple.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: www.dnsimple.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 18:23:44 2027 GMT
  host: developer.dnsimple.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: api.dnsimple.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DNSimple Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DNSimple, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DNSimple
provider_slug: dnsimple
slug: dnsimple-domain-security
source_filename: dnsimple-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dnsimple.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.dnsimple.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 18:23:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dnsimple.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dnsimple.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:ops@dnsimple.com\"\n  - 0 issue \"amazon.com\"\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dnsimple/security/dnsimple-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DNS
- Domains
---
