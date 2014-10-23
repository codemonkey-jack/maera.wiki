## Available Actions:

Below you can see a list of all the available actions in the Maera theme.

You can use these to trigger some custom behavior, or to inject your own content wherever you need.

### Generic Actions

* maera/admin/save

This action is run when the admin page is saved.

An example usage is when we import the customizer options in a shell that uses a compiler. In that case, when we perform the import we may want to trigger the shell's compiler so that the stylesheets get re-generated, caches dumped etc.

* maera/shell/include_modules

We can use this action to make our own files and resources load when the shell is initialized.

### Content-Related Actions

You can use the below actions to inject your content at any point in your theme using WordPress's [add_action](http://codex.wordpress.org/Function_Reference/add_action) function.

* maera/content/before
* maera/content/after

* maera/entry/meta
* maera/entry/footer

* maera/footer/before
* maera/footer/start
* maera/footer/content
* maera/footer/end
* maera/footer/after

* maera/header/before
* maera/header/after

* maera/in_article/top

* maera/in_loop/begin
* maera/in_loop/end

* maera/index/begin
* maera/index/end

* maera/main/before
* maera/main/after

* maera/page/after_content
* maera/page/pre_content

* maera/single/top
* maera/single/pre_content
* maera/single/after_content

* maera/teaser/start

* maera/wrap/before