Verify commits, I used Git Bash

1. SSH key gen - https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
2. GPG key gen (with armor step) - https://docs.github.com/en/github/authenticating-to-github/managing-commit-signature-verification/generating-a-new-gpg-key
3. GPG --global git adds (with signing to true) - https://docs.github.com/en/github/authenticating-to-github/managing-commit-signature-verification/signing-commits
4. Don't forget GPG password on first push, after that it won't ask for it again till next machine.