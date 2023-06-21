# 🔑 Git signing Key Walkthrough

1. Step: Read what this means: [managing-commit-signature-verification](https://help.github.com/en/github/authenticating-to-github/managing-commit-signature-verification)
2. Step: Generate the GPG key with GPGnu software (note that on a Linux distribution this may already be installed): [generating-a-new-gpg-key](https://help.github.com/en/enterprise/2.13/user/articles/generating-a-new-gpg-key).
Note that this may not be exactly following the commands displayed on this page, depending on your installed GPG version, e.g. with Linux.
One way to find out with Linux is to use `man gpg` and search if you should use `gpg` or `gpg2`. E.g., at the Amsterdam UMC Flux server this would be `gpg2 --gen-key`, where a series of questions are being asked that require the answers `RSA (default)`, `4096`.
Export public key
`gpg --output public.pgp --armor --export username(at)email`


3. Step: Add the public key (PGP) to your GitHub account (check in step 2 above how to export the full public key, using the command `gpg --armor --export <KEY-ID>`), and verify the email address associated with the key in Settings\Emails
[adding-a-new-gpg-key-to-your-github-account](https://help.github.com/en/enterprise/2.13/user/articles/adding-a-new-gpg-key-to-your-github-account)
4. Step: Automate that this key is loaded in Git and Linux (then restart terminal):
[telling-git-about-your-signing-key](https://help.github.com/en/enterprise/2.13/user/articles/telling-git-about-your-signing-key)

   Obtain the key ID:
   `gpg --list-secret-keys --keyid-format LONG`

   Note that you may need to add to your `~/.bashrc` something like this (you can use vim for this `vi ~/.bashrc` and use `source ~/.bashrc` after editing it):

   `git config --global user.signingkey 62CB89B48D645B0F` (replace by your own key)

   `export GPG_TTY=$(tty);`

5. Step: When committing, add `-S` for signing: [signing-commits](https://help.github.com/en/github/authenticating-to-github/signing-commits)

6. Recommended: Back up your key (see section below)

7. Recommended: Turn on automatic signing on your git config:

   `git config --global commit.gpgsign true`

----

### Tip for when changing computers or having lost devices
It is useful to back up your revoke key in a password manager, so in case your device gets stolen, you can revoke your key. However, this doesn’t seem to play well with Github, it will show previously signed comments as “unverified” according to this [LINK](https://github.com/isaacs/github/issues/1099). The solution seems to be to keep using the same “master-GPG key” but with a new “sub-GPG” key.

In case you need to put an old key back, that you still have on an old computer, do the same last steps as written here:

`gpg --armor --export <KEY-ID>`

The KEY-ID can be found in GitHub where it complains that a commit is unverified.

To back-up a revoke certificate (macOS):

`cd ~/.gnupg/openpgp-revocs.d` & print the corresponding `.rev` file for obtaining the revoke certificate
`gpg --armor --export <KEY-ID>` for obtaining the public key

in linux, the revoke certificate is created by:
`gpg --output revoke.asc --gen-revoke <keyid>`

----

### Tips for Windows Users

Check if you already have a GPG key:

```
gpg --list-secret-keys --keyid-format LONG
```

If there are none, generate a new key using:

```
gpg --full-generate-key
```

Use the default options (default encryption, key does not expire, key size of `4096`). Select a passphrase and write it down somewhere.

Now you should see the key in the list:

```
gpg --list-secret-keys --keyid-format LONG
```

Export your key id:

```
gpg --armor --export YOUR_KEY_ID
```

Store your key in GitHub (settings, keys etc.):

Copy your GPG key, beginning with `-----BEGIN PGP PUBLIC KEY BLOCK-----` and ending with `-----END PGP PUBLIC KEY BLOCK-----`.

Some windows users had the problem that the error `git commit signing failed: secret key not available` occurred.

[This](https://stackoverflow.com/questions/36810467/git-commit-signing-failed-secret-key-not-available) helped to fix the problem:

```
git config --global user.signingkey YOUR_SECRET_KEY
git config --global commit.gpgsign true
git config --global gpg.program "C:\Program Files (x86)\GnuPG\bin\gpg.exe"
```

On Unix you should basically be able to do almost the same, just without the last line for the `gpg.program`.

### AMC Flux server
Some Linux servers may have a too old version of Linux installed, as they prioritize older and more tested software versions rather than newer versions with newer, but less-tested, functionality. E.g. this is the case with the AMC Flux server, which runs on Redhat. To fix this issue if you work on the AMC Flux server:

* edit your startup script: `nano ~/.bashrc`
* add as last line: `source /opt/rh/rh-git29/enable;`
* then close this script (in `nano` this is `ctrl-O` for saving and `ctrl-X` for exiting)