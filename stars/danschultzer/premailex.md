---
project: premailex
stars: 199
description: Preflight for your HTML emails - inline styling and plain text.
url: https://github.com/danschultzer/premailex
---

Premailex
=========

Preflight for your HTML emails. Inlines CSS styles and converts HTML to plain text.

Features
--------

-   Inline CSS from `<style>` tags
-   Inline CSS from external `<link>` stylesheets
-   Convert HTML to plain text

Usage
-----

Convert an HTML string to plain text:

Premailex.to\_text(html)

Inline an HTML string with CSS styles defined in `<head>`:

Premailex.to\_inline\_css(html)

Example with Swoosh
-------------------

def welcome(user) do
  new()
  |> to({user.name, user.email})
  |> from({"Dr B Banner", "hulk.smash@example.com"})
  |> subject("Hello, Avengers!")
  |> render\_body("welcome.html", %{username: user.username})
  |> premail()
end

defp premail(email) do
  html \= Premailex.to\_inline\_css(email.html\_body)
  text \= Premailex.to\_text(email.html\_body)

  email
  |> html\_body(html)
  |> text\_body(text)
end

Example with Bamboo
-------------------

def welcome\_email do
  new\_email
  |> subject("Email subject")
  |> to("test@example.com")
  |> from("test@example.com")
  |> put\_text\_layout(false)
  |> render("email.html")
  |> premail()
end

defp premail(email) do
  html \= Premailex.to\_inline\_css(email.html\_body)
  text \= Premailex.to\_text(email.html\_body)

  email
  |> html\_body(html)
  |> text\_body(text)
end

HTML parser
-----------

Premailex supports `LazyHTML`, `Floki`, `Meeseeks`, and `:xmerl`.

It automatically selects the first available parser based on your `mix.exs` dependencies:

defp deps do
  \[
    {:premailex, "~> 1.0"},
    \# {:lazy\_html, "~> 0.1.11"},
    \# {:floki, "~> 0.24"},
    \# {:meeseeks, "~> 0.11"}
  \]
end

To explicitly configure which parser to use, add to your `config.exs`:

config :premailex, html\_parser: Premailex.HTMLParser.Meeseeks
\# or
config :premailex, html\_parser: Premailex.HTMLParser.LazyHTML

HTTP Client
-----------

Premailex will pull external CSS over its HTTP client. By default, Erlang's `m::httpc` adapter is used.

You can explicitly set an HTTP client adapter in the configuration:

config :premailex, http\_adapter: Premailex.HTTPAdapter.Httpc

### :httpc

SSL verification is enabled automatically. `m::httpc` only supports HTTP/1.1.

You can override the `:ssl` options to use your own trust store or verify function:

config :premailex, http\_adapter: {Premailex.HTTPAdapter.Httpc, ssl: \[cacertfile: ~c"/path/to/ca.pem"\]}

HTTPS requests configured with `ssl: [verify: :verify_none, ...]` are rejected. Pass a custom `:verify_fun` to handle verification yourself. See `Premailex.HTTPAdapter.Httpc` for more.

Installation
------------

def deps do
  \[
    {:premailex, "~> 1.0"}
  \]
end

Remember to run `mix deps.get` to install the dependencies.

LICENSE
-------

(The MIT License)

Copyright (c) 2017 Dan Schultzer & the Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the 'Software'), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED 'AS IS', WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
