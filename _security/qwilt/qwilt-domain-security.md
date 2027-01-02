---
api_specs:
- filename: qwilt-certificate-templates-api-openapi.yml
  format: yaml
  label: Qwilt Certificate Templates API
  slug: qwilt-certificate-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwilt/openapi/qwilt-certificate-templates-api-openapi.yml
- filename: qwilt-certificates-api-openapi.yml
  format: yaml
  label: Qwilt Certificates API
  slug: qwilt-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwilt/openapi/qwilt-certificates-api-openapi.yml
- filename: qwilt-origin-allow-list-api-openapi.yml
  format: yaml
  label: Qwilt Origin Allow List API
  slug: qwilt-origin-allow-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwilt/openapi/qwilt-origin-allow-list-api-openapi.yml
- filename: qwilt-publishing-operations-api-openapi.yml
  format: yaml
  label: Qwilt Publishing Operations API
  slug: qwilt-publishing-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwilt/openapi/qwilt-publishing-operations-api-openapi.yml
- filename: qwilt-site-configurations-api-openapi.yml
  format: yaml
  label: Qwilt Site Configurations API
  slug: qwilt-site-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwilt/openapi/qwilt-site-configurations-api-openapi.yml
- filename: qwilt-sites-api-openapi.yml
  format: yaml
  label: Qwilt Sites API
  slug: qwilt-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwilt/openapi/qwilt-sites-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qwilt.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cqloud.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 16:52:28 2027 GMT
  host: www.qwilt.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 14:53:48 2027 GMT
  host: docs.qwilt.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: cert-manager.cqloud.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qwilt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qwilt, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qwilt
provider_slug: qwilt
slug: qwilt-domain-security
source_filename: qwilt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qwilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 16:52:28 2027 GMT\n  hsts: false\n- host: docs.qwilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 14:53:48 2027 GMT\n  hsts: false\n- host: cert-manager.cqloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: qwilt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cqloud.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qwilt/security/qwilt-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Media
- CDN
- Edge Computing
- Video Streaming
- Open Caching
- Media Delivery
- Certificates
- Infrastructure
---
