source 'https://rubygems.org'

gemspec

group :test do
  # @prettier/plugin-ruby's vendored server.rb still calls JSON.fast_generate,
  # removed in json 3.0 (https://github.com/ruby/json/releases/tag/v3.0.0).
  # Remove this pin once https://github.com/prettier/plugin-ruby/pull/1468 merges and ships.
  gem 'json', '< 3'
  gem 'rake'
  gem 'rspec'
  gem 'rubocop', require: false
  gem 'rubocop-rake', require: false
  gem 'rubocop-rspec', require: false
  # simplecov 1.4.0 requires Ruby >= 3.4, while this gem supports Ruby 3.3.
  # Remove this pin once required_ruby_version is >= 3.4.
  gem 'simplecov', '< 1.4'
  gem 'syntax_tree', require: false
  gem 'yard', require: false
end
