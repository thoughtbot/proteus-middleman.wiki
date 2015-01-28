Proteus Middleman is set up to publish to Github Pages' Project Pages right out of the box. Setting it up to use User or Organization Pages is easy too, just follow the instructions below:

* [Read Github's documentation](https://help.github.com/articles/user-organization-and-project-pages) on the differences between the two types of pages
* We're using a gem called `middleman-deploy` to make deploying to Github Pages as easy as possible, and there are [a ton of configuration options](https://github.com/karlfreeman/middleman-deploy#git-eg-github-pages). We want to push to the `master` branch, so we just need to add one line to our configuration in `config.rb`:
```
activate :deploy do |deploy|
  deploy.build_before = true
  deploy.method = :git
  deploy.branch = 'master'
end
```
* Make sure your repo on Github also follows the convention of `username.github.io`.
* If you are wanting to use a custom domain, make sure to [follow Github's documentation](https://help.github.com/articles/setting-up-a-custom-domain-with-github-pages) for that too. You will want to place the `CNAME` file in the root of the `/source` directory to make sure it ends up in the right place.