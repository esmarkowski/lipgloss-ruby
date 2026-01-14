# frozen_string_literal: true

source "https://rubygems.org"

gemspec

# Optional local development overrides (monorepo).
#
# By default we rely on RubyGems (or locally installed gems) so this Gemfile is
# portable. To use sibling checkout in this workspace:
#   CHARM_RUBY_USE_PATH=1 bundle install
if ENV["CHARM_RUBY_USE_PATH"] == "1"
  gem "charm-native", path: "../charm-native"
end

gem "irb"
gem "maxitest", "~> 7.0"
gem "rake", "~> 13.0"
gem "rake-compiler", "~> 1.3"
gem "rake-compiler-dock", "~> 1.11"
gem "rbs-inline", "~> 0.12"
gem "rubocop"
gem "steep", "~> 1.10"
