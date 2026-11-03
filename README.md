# canopy/code

Syntax highlighting for Canopy applications. Tokenizes source code in 35 languages and renders highlighted output as Html or plain text, with type-safe scoped styling via `canopy/css`.

## Quick Start

```canopy
import Code

view : Html msg
view =
    Code.toHtml "canopy" "type Msg = Increment | Decrement"
```

No `<style>` injection needed — `toHtml` uses the One Dark theme with `Css.css` scoped styles by default.

## Choosing a Theme

```canopy
import Code
import Code.Theme

view : Html msg
view =
    Code.toHtmlWithTheme Code.Theme.github "canopy" "type Msg = Inc | Dec"
```

Four built-in themes: `github`, `oneDark`, `dracula`, `solarizedLight`.

## Supported Languages

| Language   | Aliases              |
|------------|----------------------|
| Canopy     | canopy, can, elm     |
| JavaScript | javascript, js       |
| TypeScript | typescript, ts       |
| HTML       | html, htm            |
| CSS        | css                  |
| JSON       | json                 |
| Haskell    | haskell, hs          |
| Python     | python, py           |
| Bash       | bash, sh, shell, zsh |
| SQL        | sql                  |
| ...and 25 more |                  |

## Markdown Integration

```canopy
import Code
import Markdown
import Markdown.Renderer

renderer =
    Markdown.Renderer.defaultHtmlRenderer
        |> Markdown.Renderer.withCodeBlock Code.forMarkdown
```

Use `Code.forMarkdownWithTheme` to pick a different theme:

```canopy
renderer =
    Markdown.Renderer.defaultHtmlRenderer
        |> Markdown.Renderer.withCodeBlock (Code.forMarkdownWithTheme Code.Theme.dracula)
```

## Custom Rendering

```canopy
import Code.Highlight exposing (defaultStyledRenderer, withKeyword, renderTokens)
import Code.Language.Canopy as Canopy
import Code.Theme

customRenderer =
    defaultStyledRenderer Code.Theme.oneDark
        |> withKeyword (\s -> Html.strong [] [ Html.text s ])

view source =
    renderTokens customRenderer (Canopy.tokenize source)
```

## Extending Themes

Replace or extend a theme's container (background, padding, font, border)
while keeping all of its token colors:

```canopy
import Css
import Css.Value exposing (px, transparent, zero)
import Code.Theme

-- Code blocks that blend into any parent card
cardTheme =
    Code.Theme.oneDark
        |> Code.Theme.withContainer
            [ Css.backgroundColor transparent
            , Css.padding (px 16)
            ]

-- Keep GitHub's container, just square the corners
squareGithub =
    Code.Theme.github
        |> Code.Theme.extendContainer [ Css.borderRadius zero ]
```

`Theme` is a plain record, so any other field can be overridden with record
update syntax:

```canopy
import Css
import Css.Value exposing (underline)
import Code.Theme

myTheme =
    { Code.Theme.oneDark
        | keyword = Code.Theme.oneDark.keyword ++ [ Css.textDecoration underline ]
    }
```

## Class-Based Rendering (Legacy)

For users who prefer external CSS with class names:

```canopy
import Code.Highlight exposing (defaultHtmlRenderer, renderTokens)
import Code.Language.Canopy as Canopy

view source =
    renderTokens defaultHtmlRenderer (Canopy.tokenize source)
```

This emits `<span class="code-keyword">` etc. and requires external CSS targeting `.code-*` classes.
