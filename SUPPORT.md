# Support

Thanks for using ecx. If something is not working, this page explains where to look first and what to include when you ask for help.

## Before opening an issue

1. Read the relevant guide in the `docs` folder, especially `docs/troubleshooting.md` for common problems.
2. Run `ecx doctor` and check whether it reports a problem with your setup.
3. Confirm that you are on the latest release, or try the latest version of the `main` branch if you installed from source.
4. Search the existing issues to see whether the problem has already been reported.

## Opening an issue

If you still need help, open an issue and include:

- What you were trying to do and what happened instead.
- Steps to reproduce the problem, including the exact `ecx` command where relevant.
- Your operating system, the coding agent or agents you are using with ecx, and how you installed ecx.
- The output of `ecx doctor`, with tokens, passwords, private notes, and other secrets removed.
- Relevant error messages or logs, again with private content removed.

Please never paste the contents of your memory vault, private notes, or credentials into a public issue.

## Security problems

Do not report security vulnerabilities in a public issue. Follow the guidance in `SECURITY.md` instead.
