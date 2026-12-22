<div class="intro">

**PHP.GT** is a collection of web development tools built around a simple belief: **writing software should be fun**. Together, these tools form [**WebEngine**](https://www.php.gt/webengine/), an ergonomic toolkit for building web applications that are a pleasure to write, read and maintain.

Start with a plain HTML file. Introduce PHP when you need it. Bring your pages to life using the same familiar DOM techniques you'd use in the browser.

> + Start with static HTML
> + Split pages into templates and components
> + Bind data automatically to the DOM
> + Debug using familiar HTTP techniques
> + Enjoy live-updating pages out of the box

</div>

# Minimalist, modular, modern PHP development

## Code is written for people

There's a particular satisfaction in taking an idea, writing a few lines of code, and seeing it come to life in a web browser. That satisfaction should last throughout the lifetime of a project.

Coming back to a project you haven't touched in six months should feel familiar. Opening somebody else's project for the first time should be an opportunity to explore. Adding a new feature should be an enjoyable exercise in problem solving.

PHP.GT is built on the belief that much of what a framework offers can be achieved by **eliminating code rather than adding more**, leaving you with an application that's easy to understand, easy to change, and enjoyable to work on.

<div class="example">

```html
<!doctype html>
<h1>Hello, <span data-bind:text="name">you</span>!</h1>

<form>
	<label>
		<span>Your name, please!</span>
		<input name="name" required placeholder="e.g. Ada Lovelace" />
	</label>

	<button name="do" value="greet">Greet</button>
</form>
```

```php
<?php
use GT\Input\Input;
use GT\DomTemplate\Binder;

function do_greet(Input $input, Binder $binder):void {
	$binder->bindData($input);
}
```

Even if you've never used WebEngine before, you can probably work out what this code does. That's intentional.
  
</div>

# Who is GT for?

People who enjoy writing code.

Whether you're learning how to build your first website or you've been developing web applications for decades, PHP.GT is designed to encourage curiosity and experimentation, and through that comes a good understanding of how things work.

If you're just getting started, WebEngine provides a sensible set of defaults so you can concentrate on building something interesting. As your application grows, you can explore the individual tools that make it work, right down to the source code.

Each GT repository can be used independently. If all you need is a way to manipulate an HTML document, handle an HTTP request or query a database, you're welcome to pick up just that part.

WebEngine brings everything together into a framework capable of powering anything from a personal homepage to an application serving millions of users.

Have a go by following the [quick start guide](https://www.php.gt/docs/webengine/quick-start/).

# A pleasure to come back to

Most software spends considerably longer being maintained than it does being built.

The developer who comes along to fix a bug or change how something works deserves as much consideration as the developer who started the project. Quite often, they're the same person!

PHP.GT encourages applications built around familiar web standards, straightforward control flow and small, understandable pieces of functionality.

You should be able to open a project, follow a request from the browser through your PHP code and back again, and understand what happens along the way.

Knowing how something works gives you the confidence to change it, and that's where a lot of the fun begins.

# Get to know GT

The PHP.GT project is made up of a [collection of repositories](https://github.com/orgs/phpgt/repositories) that can all be used indipendently, but are designed to be used together, as part of the WebEngine framework.

## WebEngine

Read the [core principals of WebEngine][webengine-core-principals], or follow the [_Hello, You!_ tutorial][webengine-hello-you] for a good overview of the development process in WebEngine applications.

To fully understand the tech that builds WebEngine applications, [the request-response lifecycle][webengine-request-response] exposes the logic that makes WebEngine work, from the first line of the first PHP script, all the way through to the page being sent back to the browser.

## The Document Object Model (DOM)

Modern web development is underpinned by the DOM, but using its benefits is usually constrained to the client-side.

Having a [full-featured DOM][dom] in your server-side code enhances the way dynamic pages can be built. Utilising a standardised object-oriented interface means the page can be ready-processed as [Multi-page Applications (MPAs)][webengine-mpa], benefitting browsers, web servers, content delivery networks, and end-users.

On top of the standard DOM API, you can take advantage of [intuitive templating][domtemplate], [server-side validation][domvalidation], and more.

## Bring your own database

There's [no database connection made until you use one][webengine-lazy-services], so you're not forced to use any technologies until they're a requirement of your application's functionality - sometimes a directory structure or a CSV file is all you need!

The [Object Relational Mapper (ORM)][orm] automates database persistence, but allows you to get your hands dirty with [custom SQL queries][orm-custom-sql] when you need to.

## The full stack

Client-side development is handled automatically through the [build process][build]. A sensible set of [default build steps][webengine-build] can be extended when needed.

**Flux** is a [micro framework on the client side][flux] gives your pages live updates and transitions out of the box.

# Get involved

If you've never developed anything in PHP before, take a look at [the basics of PHP and WebEngine][webengine-core-principals]. The guide covers the steps involved in getting a PHP development environment up and running on your computer, and then goes on to explain the basics of PHP syntax and getting started with WebEngine application development.

If you're familiar with starting PHP projects using Composer, head over to the [quick start guide][webengine-quick-start] - you'll be up and running in 30 seconds.

## Contributing to open source

If you've found a bug, or have a feature request, read the guide on [how to contribute issues to PHP.GT][gt-contributing-issues].

If you're interested in contributing code, but don't know where to start, learn [how to contribute to open source by creating a pull request][gt-contributing] to be guided in finding an issue to implement or fix, coding the feature, and submitting your first pull request.

[gt-contributing]: https://www.php.gt/contributing/
[gt-contributing-issues]: https://www.php.gt/contributing/#report-a-bug
[webengine-request-response]: https://www.php.gt/docs/webengine/request-response-lifecycle/
[webengine-hello-you]: https://www.php.gt/docs/webengine/hello-you-tutorial/
[webengine-core-principals]: https://www.php.gt/docs/webengine/core-principals/
[dom]: https://www.php.gt/dom/
[dom-standards]: https://www.php.gt/docs/dom/standards/
[webengine-mpa]: https://www.php.gt/docs/webengine/SPA-vs-MPA/
[domtemplate]: https://www.php.gt/domtemplate/
[domvalidation]: https://www.php.gt/domvalidation/
[orm]: https://www.php.gt/orm/
[orm-custom-sql]: https://www.php.gt/sqlbuilder/
[webengine-lazy-services]: https://www.php.gt/docs/webengine/service-container/
[build]: https://www.php.gt/build/
[webengine-build]: https://www.php.gt/docs/webengine/Client-side-compilation/
[flux]: https://www.php.gt/flux/
[webengine-quick-start]: https://www.php.gt/docs/webengine/quick-start/
