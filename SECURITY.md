# Security policy

This policy covers every public repository under
[github.com/simomistralii](https://github.com/simomistralii). A repository's own `SECURITY.md`
adds what is in scope for that project; where the two differ on *how to report*, this file wins.

## The labs are unaudited

They are research and teaching code. Several implement cryptography in pure Python that is not
constant time. Do not use them to hold value, sign anything that matters, or protect a real key.
There is no bug bounty.

## How to report a vulnerability

1. Open the repository's **Security** tab and choose **Report a vulnerability**. That creates a
   private advisory that only the maintainer can read.
2. That button is the only reporting channel: there is no security email address. If a
   repository does not show it yet, open an issue there titled "Security contact request",
   with no details, and the maintainer will open a private advisory for you.

Please do not open a public issue, discussion or pull request for a vulnerability until it is
fixed.

Never send a real seed phrase, private key, password or API key, yours or anyone's. A test
vector or a throwaway key reproduces any bug these projects can have.

## What to include

- the repository and the version or commit;
- what the problem is, in one or two sentences;
- the shortest input or script that shows it;
- what you expected instead, and what an attacker could do with it.

## What happens next

These are goals, not promises: the labs are maintained by one person in spare time.

| Step | Goal |
| --- | --- |
| Acknowledge the report | within 7 days |
| Say whether it is a vulnerability, and how serious | within 30 days |
| Fix, or explain why it will not be fixed | as fast as the fix allows |

Fixes land on `main` and in the project's `CHANGELOG.md`. Once a fix is released, a GitHub
security advisory is published for anything that was a real vulnerability, crediting you unless
you ask not to be named. If no fix is ready after 90 days, we agree a disclosure date with you
rather than keep it quiet indefinitely.

## What is usually not a vulnerability

- A limitation a project already documents, such as pure-Python code not being constant time.
- A slow algorithm on a hard input, when the project is about that hardness.
- A third-party node or endpoint returning wrong data, when the project says it trusts its nodes.
- A wrong answer with no security consequence. Please open a normal issue: it is just as welcome.

## Supported versions

The latest release, or `main` where a project has no releases. Older versions are not patched.

## Who handles reports

The security roles and how a report is triaged are described in
[governance/SECURITY-REVIEW.md](https://github.com/simomistralii/governance/blob/main/SECURITY-REVIEW.md).
