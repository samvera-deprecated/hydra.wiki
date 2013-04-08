
# Goals

# Explanation

# Steps

### Step 1: Install the rspec and rspec-rails gems

In your Gemfile
```ruby
group :development, :test do
  gem "rspec"
  gem "rspec-rails"
end
```
On the Command line
```text
bundle install
```

### Step 2: Run the rspec rails generator

On the Command line
```text
rails generate rspec:install
```

### Step 3: Commit your changes

```text
git add .
git commit -m"added rspec"
```

# Next Steps
Return to the [[Dive into Hydra]] page.
