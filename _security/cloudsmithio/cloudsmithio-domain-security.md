---
api_specs:
- filename: cloudsmithio-metadata-api-openapi.yml
  format: yaml
  label: Cloudsmithio Metadata API
  slug: cloudsmithio-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsmithio/openapi/cloudsmithio-metadata-api-openapi.yml
- filename: cloudsmithio-package-api-openapi.yml
  format: yaml
  label: Cloudsmithio Package API
  slug: cloudsmithio-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsmithio/openapi/cloudsmithio-package-api-openapi.yml
- filename: cloudsmithio-user-api-openapi.yml
  format: yaml
  label: Cloudsmithio User API
  slug: cloudsmithio-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudsmithio/openapi/cloudsmithio-user-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudsmith.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - slack
  - stripe
- bimi: true
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudsmith.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar 14 17:30:43 2027 GMT
  host: cloudsmith.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 21:16:24 2027 GMT
  host: docs.cloudsmith.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 17 21:25:16 2027 GMT
  host: api.cloudsmith.io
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
name: Cloudsmithio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudsmithio, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cloudsmithio
provider_slug: cloudsmithio
slug: cloudsmithio-domain-security
source_filename: cloudsmithio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudsmith.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 17:30:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.cloudsmith.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 21:16:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cloudsmith.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 21:25:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cloudsmith.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - google\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloudsmith.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudsmithio/security/cloudsmithio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artifact Management
- Software Supply Chain
- Security
- DevOps
- Cloud
---
