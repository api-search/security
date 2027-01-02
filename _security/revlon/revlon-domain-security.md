---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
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
  domain: revlon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - facebook
  - google
hosts:
- cert_expires: Jun 24 23:59:59 2027 GMT
  host: www.revlon.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: corporate.revlon.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Revlon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revlon, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Revlon
provider_slug: revlon
slug: revlon-domain-security
source_filename: revlon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.revlon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: corporate.revlon.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: revlon.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revlon/security/revlon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Antiperspirant
- Beauty
- Beauty Tools
- Chapter 11
- Color Cosmetics
- Consumer Beauty
- Cosmetics
- Deodorant
- EDI
- Elizabeth Arden
- Fragrance
- Hair Care
- Hair Color
- Licensed Brands
- Mass Market
- Nail Care
- Personal Care
- Post Bankruptcy
- Prestige
- Private Company
- Shopify
- Skincare
- Supplier Portal
---
