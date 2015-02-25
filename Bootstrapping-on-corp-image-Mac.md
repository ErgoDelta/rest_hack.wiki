Bower was failing to download dependencies -- turns out it's likely due to port 22 being blocked by the Mac corp image.  Workaround is to make git use https instead of git protocol by default -- works like a champ now:

    git config --global url."https://".insteadOf git://
