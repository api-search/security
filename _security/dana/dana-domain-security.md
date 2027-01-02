---
api_specs:
- filename: dana-availability-api-openapi.yml
  format: yaml
  label: Dana Availability API
  slug: dana-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dana/openapi/dana-availability-api-openapi.yml
- filename: dana-orders-api-openapi.yml
  format: yaml
  label: Dana Orders API
  slug: dana-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dana/openapi/dana-orders-api-openapi.yml
- filename: dana-parts-api-openapi.yml
  format: yaml
  label: Dana Parts API
  slug: dana-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dana/openapi/dana-parts-api-openapi.yml
- filename: dana-pricing-api-openapi.yml
  format: yaml
  label: Dana Pricing API
  slug: dana-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dana/openapi/dana-pricing-api-openapi.yml
- filename: dana-shipping-api-openapi.yml
  format: yaml
  label: Dana Shipping API
  slug: dana-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dana/openapi/dana-shipping-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/2209672455"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dana.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: danaaftermarket.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 09:13:39 2027 GMT
  host: www.dana.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.danaaftermarket.com
  https: false
  https_record:
    present: false
- host: api.danaaftermarket.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dana, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dana
provider_slug: dana
slug: dana-domain-security
source_filename: dana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:13:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.danaaftermarket.com\n  https_record:\n    present: false\n  https: false\n- host: api.danaaftermarket.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: dana.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/2209672455\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: danaaftermarket.com\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dana/security/dana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Aftermarket
- Auto Parts
- Drivetrain
- E-Commerce
- Supply Chain
- Fortune 500
---
