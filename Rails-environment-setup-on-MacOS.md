
### Prerequisite
#### Install sql
```
brew install sqlite3
```

### Use rbenv as ruby version manager

#### Install rbenv
```
brew install rbenv ruby-build
```

#### Add rbenv to bash so that it loads every time you open a terminal
without doing this, cannot set global ruby version
```
env | grep PATH
export PATH="$HOME/.rbenv/bin:$PATH"
eval "$(rbenv init -)
```
#### List availble ruby version
```
rbenv install -l
```

#### Install ruby with version
```
rbenv install 3.1.0
rbenv global 3.1.0 || rbenv local 3.1.0
```

check ruby version
```
ruby -v
```

#### Re-install nokogiri 
Everytime change ruby version will need re-install nokogiri otherwise will get require': cannot load such file -- nokogiri/nokogiri (LoadError)
```
sudo gem install nokogiri
bundle install
```

#### Install Rails

without specific version
```
sudo gem install rails
```
Rails is now installed, but in order for us to use the rails executable, we need to tell rbenv to see it:
```
rbenv rehash
```
with specific version
```
sudo gem install rails --version 7.0.2
```

check rails version
```
rails -v
```

### Now we are all set, ready to start a rails project.
*project name need to be all lowercase and a-z character only*
```
rails new [project name]
cd [project name]
rails server
```

### Reference
* [Rails](https://guides.rubyonrails.org/v7.0/getting_started.html)
* [gorails](https://gorails.com/setup/osx/11-big-sur)

