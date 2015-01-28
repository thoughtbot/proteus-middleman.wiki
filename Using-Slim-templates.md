Middleman supports Haml by default, but adding Slim is easy.

* Add this line to your `Gemfile`:
```
gem "slim"
```
* Run `bundle install` from your terminal
* Change the file extensions in `/source/views` from `.haml` to `.slim` and convert your markup.

That's it!

By the way, the [Slim docs](http://slim-lang.com) are a great resource, and [HTML2Slim](https://html2slim.herokuapp.com) is a really handy way to convert templates easily.