---
api_specs:
- filename: tenor-autocomplete-api-openapi.yml
  format: yaml
  label: Tenor Autocomplete API
  slug: tenor-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenor/openapi/tenor-autocomplete-api-openapi.yml
- filename: tenor-categories-api-openapi.yml
  format: yaml
  label: Tenor Categories API
  slug: tenor-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenor/openapi/tenor-categories-api-openapi.yml
- filename: tenor-featured-api-openapi.yml
  format: yaml
  label: Tenor Featured API
  slug: tenor-featured-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenor/openapi/tenor-featured-api-openapi.yml
- filename: tenor-posts-api-openapi.yml
  format: yaml
  label: Tenor Posts API
  slug: tenor-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenor/openapi/tenor-posts-api-openapi.yml
- filename: tenor-registershare-api-openapi.yml
  format: yaml
  label: Tenor Registershare API
  slug: tenor-registershare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenor/openapi/tenor-registershare-api-openapi.yml
- filename: tenor-search-api-openapi.yml
  format: yaml
  label: Tenor Search API
  slug: tenor-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenor/openapi/tenor-search-api-openapi.yml
- filename: tenor-search-suggestions-api-openapi.yml
  format: yaml
  label: Tenor Search Suggestions API
  slug: tenor-search-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenor/openapi/tenor-search-suggestions-api-openapi.yml
- filename: tenor-trending-terms-api-openapi.yml
  format: yaml
  label: Tenor Trending Terms API
  slug: tenor-trending-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenor/openapi/tenor-trending-terms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tenor.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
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
- cert_expires: Jan 25 17:32:49 2027 GMT
  host: tenor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: developers.google.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:36:04 2027 GMT
  host: tenor.googleapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tenor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tenor, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tenor
provider_slug: tenor
slug: tenor-domain-security
source_filename: tenor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tenor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:32:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: tenor.googleapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:36:04 2027 GMT\n  hsts: null\ndomains:\n- domain: tenor.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenor/security/tenor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GIFs
- Animated Images
- Search
- Media
- Google
---
