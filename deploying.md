# Deploying your project

We deploy with [Capistrano](https://github.com/capistrano/capistrano).

### Prerequisites
Before you can deploy, you will need to make sure your system meets the [deployment prerequisites](deployment-prerequisites). Obviously, the general [Golem prerequisites](prerequisites) need to be met as well.

### Deploying your code

Once you’ve got it all set up, it’s really easy:
```
cd ~/Sites/my_little_pony_forum
cap staging deploy
```
If you want to deploy a different branch than master, you can specify so in **/applications/configs/deploy.rb** in your project folder, specifying the **branch** parameter:
```
#!ruby
task :staging do
  server "example.com", :app, :web, :db, :primary => true
  set :deploy_to, "/path/to/httproot"
  set :user, "my-ssh-user"
  set :garp_env, "staging"
  set :branch, "develop"
end
```