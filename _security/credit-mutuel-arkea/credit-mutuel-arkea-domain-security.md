---
description: ''
domains:
- caa:
  - 0 issue "globalsign.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "pki.goog"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: arkea.com
  spf: true
hosts:
- host: arkea.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crédit Mutuel Arkéa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crédit Mutuel Arkéa, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Crédit Mutuel Arkéa
provider_slug: credit-mutuel-arkea
slug: credit-mutuel-arkea-domain-security
source_filename: credit-mutuel-arkea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arkea.com\n  https: false\ndomains:\n- domain: arkea.com\n  dnssec: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/credit-mutuel-arkea/security/credit-mutuel-arkea-domain-security.yml
summary_line: DMARC
tags:
- Company
- Banking
- Financial Services
- Insurance
- France
- Cooperative Banking
---
