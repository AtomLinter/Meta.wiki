If your provider is using `activationHooks` to delay the package loading till it is actually being used, then you will need to specify _every_ language package that provides that grammar in your hooks. The list of commonly used names are provided below:

* Python
  * `language-python`
  * `MagicPython`
  * `django-atom`
  * `atom-django`
* Ruby
  * `language-ruby`
  * `language-ruby-on-rails`
  * `language-chef`
* Javascript
  * `language-javascript`
* YAML
  * `language-yaml`
* CoffeeScript
  * `language-coffee-script`
* ShellScript
  * `language-shellscript`