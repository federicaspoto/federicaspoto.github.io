# Federica Spoto's website

The template for this website is based on [Hydejack](https://hydejack.com/), documentation available [here](https://hydejack.com/docs/)

## Quick Start
### Running locally
1. Clone repository (git users), or [download] and unzip.
2. Open terminal, `cd` into root directory (where `_config.yml` is located)
3. Install Node on your machine
    3.1 macOS (Homebrew): `brew install node`
    3.2 Ubuntu/Debian: `sudo apt-get install -y nodejs npm`
4. Run `bundle config set force_ruby_platform true` to ensure precompiled gem when possible 
5. Run `bundle install` 
4. Run `bundle exec jekyll serve`
5. Open localhost website

### If the bundle installation does not work, you need to install an update Ruby version
1. Run `brew update`
2. Run `brew install ruby@3.3`
3. Add path to shell: 
    3.1 `echo 'export PATH="/usr/local/opt/ruby@3.3/bin:$PATH"' >> ~/.zshrc`
    3.2 `echo 'export PATH="/usr/local/lib/ruby/gems/3.3.0/bin:$PATH"' >> ~/.zshrc`
4. Execute the changes: `exec zsh -l`
5. Then update:
```bash
ruby -v
gem install bundler
bundle config set path 'vendor/bundle'
bundle install
bundle exec jekyll serve --livereload
```
