source 'https://rubygems.org'

# bundle install
# bundle exec jekyll serve
# bundle update github-pages

# Use `github-pages` instead of `jekyll`
# gem "jekyll", "~> 4.3.2"
gem 'github-pages', '~> 228', group: :jekyll_plugins

# Jekyll and its dependencies require these gems on Ruby 3.4.
gem 'base64'
gem 'bigdecimal'
gem 'csv'

# Theme
gem 'minima', '~> 2.5'

group :jekyll_plugins do
  gem 'jekyll-feed', '~> 0.12'
end

# Windows and JRuby does not include zoneinfo files
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem 'tzinfo', '>= 1', '< 3'
  gem 'tzinfo-data'
end

# Performance-booster for watching directories on Windows
gem 'wdm', '~> 0.1', platforms: %i[mingw x64_mingw mswin]

# github-pages does not include webrick by default
gem 'webrick', '~> 1.8'

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds since newer versions of the gem do not have a Java counterpart.
gem 'http_parser.rb', '~> 0.6.0', platforms: [:jruby]

# Code static check
gem 'rubocop', group: 'development', require: false
