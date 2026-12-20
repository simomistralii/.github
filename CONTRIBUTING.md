# Contributing

Thank you for helping. This guide applies to every public repository under
[github.com/simomistralii](https://github.com/simomistralii). A repository's own
`CONTRIBUTING.md`, where there is one, has its setup and local checks and comes first.

## Before you start

- **A bug or a small fix:** open a pull request straight away, or an issue if you are not sure it
  is a bug.
- **A new feature in one lab:** open an issue first, so we can agree on the approach before you
  spend time on it.
- **A change that crosses labs, breaks a public interface, or touches cryptography, signing,
  key handling or which hosts a lab may contact:** write an RFC in
  [simomistralii/governance](https://github.com/simomistralii/governance/tree/main/rfcs) first.
  The RFC README says when one is needed and how it is decided.
- **A vulnerability:** do not open an issue or a pull request. Follow [SECURITY.md](SECURITY.md).

## Ground rules for every lab

- **Write a test that fails without your change.** Use the published test vectors where a
  standard has them.
- **Claim only what the code does and a test shows.** A README sentence that the code does not
  back is a bug.
- **No hosted RPC providers, explorers or analytics** where a lab says it runs on your own nodes.
- **No secrets in issues, commits or tests.** Use test vectors and throwaway keys.
- **Keep a pull request to one change.** Say what changed and why, and paste the output of the
  checks you ran.

## Review

The maintainer reviews every pull request. Changes listed in
[governance/SECURITY-REVIEW.md](https://github.com/simomistralii/governance/blob/main/SECURITY-REVIEW.md)
get a security review as well. A pull request is merged when CI is green and review is done;
if it is declined, the reason is written on it.

## Your name on your work

Your commits keep your name. Contributions are licensed under each repository's `LICENSE`
(MIT for the labs), the same terms as the code you are changing.

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
