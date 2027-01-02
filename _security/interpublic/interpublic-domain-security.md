---
api_specs:
- filename: interpublic-wp-v2-api-openapi.yml
  format: yaml
  label: Interpublic Group WordPress Wp/v2 API
  slug: wp-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interpublic/openapi/interpublic-wp-v2-api-openapi.yml
- filename: interpublic-wp-abilities-v1-api-openapi.yml
  format: yaml
  label: Interpublic Group WordPress Abilities API
  slug: wp-abilities-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interpublic/openapi/interpublic-wp-abilities-v1-api-openapi.yml
- filename: interpublic-oembed-1-0-api-openapi.yml
  format: yaml
  label: Interpublic Group oEmbed API
  slug: oembed-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interpublic/openapi/interpublic-oembed-1-0-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: interpublic.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - cisco
  - docusign
  - google
  - miro
  - openai
  - postman
- bimi: false
  caa:
  - 0 issue "letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/53691143"
  - 0 iodef "mailto:caa@wordpress.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wordpress.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 15:33:42 2027 GMT
  host: www.interpublic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 15:35:11 2027 GMT
  host: developer.wordpress.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 15:04:07 2027 GMT
  host: oembed.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Interpublic Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Interpublic Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Interpublic Group
provider_slug: interpublic
slug: interpublic-domain-security
source_filename: interpublic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.interpublic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 15:33:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.wordpress.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:35:11 2027 GMT\n  hsts: false\n- host: oembed.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 15:04:07 2027 GMT\n  hsts: false\ndomains:\n- domain: interpublic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - miro\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wordpress.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/53691143\"\n  - 0 iodef \"mailto:caa@wordpress.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/interpublic/security/interpublic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Marketing
- Fortune 500
- Holding Company
- Media
- Content
- WordPress
- Newsroom
---
