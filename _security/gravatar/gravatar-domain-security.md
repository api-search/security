---
api_specs:
- filename: gravatar-avatars-api-openapi.yml
  format: yaml
  label: Gravatar Avatars API
  slug: gravatar-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravatar/openapi/gravatar-avatars-api-openapi.yml
- filename: gravatar-experimental-api-openapi.yml
  format: yaml
  label: Gravatar Experimental API
  slug: gravatar-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravatar/openapi/gravatar-experimental-api-openapi.yml
- filename: gravatar-profiles-api-openapi.yml
  format: yaml
  label: Gravatar Profiles API
  slug: gravatar-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravatar/openapi/gravatar-profiles-api-openapi.yml
- filename: gravatar-qr-code-api-openapi.yml
  format: yaml
  label: Gravatar Qr Code API
  slug: gravatar-qr-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravatar/openapi/gravatar-qr-code-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/36334489"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gravatar.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 17:11:49 2027 GMT
  host: www.gravatar.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 22:52:24 2027 GMT
  host: docs.gravatar.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 17:11:49 2027 GMT
  host: 0.gravatar.com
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
name: Gravatar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gravatar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gravatar
provider_slug: gravatar
slug: gravatar-domain-security
source_filename: gravatar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gravatar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:11:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.gravatar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 22:52:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: 0.gravatar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:11:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gravatar.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/36334489\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gravatar/security/gravatar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Avatars
- Identity
- Profiles
- Social
- Image
- GraphQL
- REST
---
