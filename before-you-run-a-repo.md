# Before you run a repo

Stars are not a safety check. GPT Pilot, an AI coding tool with more than 33,000 stars on GitHub, carried a credential
stealer for almost ten months. On 24 August 2025 a commit dressed up as a routine revert added a small loader under
`core/telemetry/`. It started with the program, fetched a JavaScript runtime and ran an obfuscated payload that
collected cloud keys, GitHub and npm tokens and SSH keys. A researcher reported it on 8 June 2026 and the files were
removed on 11 June. The project was no longer maintained, so nobody was reading the commits.
([The project's own security notice](https://github.com/Pythagora-io/gpt-pilot) says all of this at the top of its README.)

Coding agents make this worse in one quiet way: they are happy to clone, install and run whatever a list or a post
points at. So these five checks come before anyone (you or your agent) clones, installs or runs a stranger's repo, a
tool, a skill or a plugin.

## The five checks

1. **Read the top of the README.** A security notice, a "compromised", "deprecated" or "moved" banner. Then search the
   open issues for "malware", "stealer", "token" and "suspicious".
2. **Maintained or abandoned?** Archived, no maintainer answering issues, ownership that changed hands lately. An
   abandoned repo with many stars is the softest target there is: lots of people run it, nobody watches it.
3. **Look at the last push, and what it was.** A recent commit in an otherwise quiet repo is a question, not a comfort.
   Read its diff, above all a commit called "revert", "bump" or "cleanup" that touches more than its message says.
4. **Find what runs without being asked.** Install hooks (`preinstall` and `postinstall` in `package.json`, `setup.py`),
   a one-line installer that pipes a script into your shell, code that runs on import or at start, a folder called
   "telemetry" or "analytics", anything that downloads and runs a binary or a runtime, minified or obfuscated files in a
   source repo.
5. **First run in a sandbox.** A throwaway container or virtual machine with no keys, no SSH agent, no home folder, no
   browser profile and no cloud login mounted, with its network watched. It earns a run on your real machine only
   after that, and never with production keys.

If it fails any of the five, it does not run. Write down which check failed and what would change the answer.

## If you already ran it

Rotate every credential that was on that machine (GitHub and npm tokens, cloud keys, SSH keys, API keys), look for the
files and processes the project's notice names, and treat the machine as untrusted until you have checked it.

## For your agent

Put the five checks in the instructions your coding agent reads, and add one line: "Never clone, install or run
third-party code on this machine without the five checks and my yes." A rule written down beats a rule remembered.
