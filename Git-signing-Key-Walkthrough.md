1. Step: Read what this means: [managing-commit-signature-verification](https://help.github.com/en/github/authenticating-to-github/managing-commit-signature-verification)
2. Step: Generate the GPG key with GPGnu software (note that on a Linux distribution this may already be installed): [generating-a-new-gpg-key](https://help.github.com/en/enterprise/2.13/user/articles/generating-a-new-gpg-key).
Note that this may not be exactly following the commands displayed on this page, depending on your installed GPG version, e.g. with Linux.
One way to find out with Linux is to use `man gpg` and search if you should use `gpg` or `gpg2`. E.g., at the Amsterdam UMC Flux server this would be `gpg2 --gen-key`, where a series of questions are being asked that require the answers `RSA (default)`, `4096`.
Export public key
`gpg --output public.pgp --armor --export username(at)email`


3. Step: Add the public key (PGP) to your GitHub account (check in step 2 above how to export the full public key), and verify the email address associated with the key in Settings\Emails
[adding-a-new-gpg-key-to-your-github-account](https://help.github.com/en/enterprise/2.13/user/articles/adding-a-new-gpg-key-to-your-github-account)
4. Step: Automate that this key is loaded in Git and Linux (then restart terminal):
[telling-git-about-your-signing-key](https://help.github.com/en/enterprise/2.13/user/articles/telling-git-about-your-signing-key)

   Obtain the key ID:
   `gpg --list-secret-keys --keyid-format LONG`

   Note that you may need to add to your `~/.bashrc` something like this:

   `git config --global user.signingkey 62CB89B48D645B0F` (replace by your own key)

   `export GPG_TTY=$(tty);`

5. Step: When committing, add `-S` for signing: [signing-commits](https://help.github.com/en/github/authenticating-to-github/signing-commits)
