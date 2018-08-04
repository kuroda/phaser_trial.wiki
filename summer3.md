```
  239  ssh-keygen
  240  cat ~/.ssh/id_rsa.pub
  241  git remote add kuroda git@github.com:kuroda/phaser_trial.git
  242  git fetch kuroda
  243  git status
  244  git add .
  245  git status
  246  git commit -m "Add pond tile"
  247  git config --global user.email "t-kurod@oiax.jp"
  248  git config --global user.name "Tsutomu Kuroda"
  249  git commit -m "Add pond tile"
  250  git status
  251  git checkout -b add-pond
  252  git push -u kuroda add-pond
```