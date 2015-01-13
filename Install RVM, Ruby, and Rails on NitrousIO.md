Follow the two initial steps in [RVM's][1] installation guide.

```
gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3
\curl -sSL https://get.rvm.io | bash
```

The console will output a couple of warnings. You must amend `.bash_profile` to source `~/.profile`, and unset the current gem set. Open `~/.bash_profile` (click the "Show Hidden Files" button if `.bash_profile` isn't visible) and add the following line.

```
source ~/.profile
```

Then run the following command in the console.

```
unset GEM_HOME
```

Restart the console, and install Ruby.

```
rvm list known
rvm install [version]
```

Install Rails.

```
gem install rails
```

[1]: https://rvm.io/rvm/install