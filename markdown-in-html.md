# `markdown-in-html` extra

The `markdown-in-html` extra allows for the use of the `markdown="1"` attribute in a block HTML tag, to have markdown processing be done on its contents. It is similar to the [PHP Markdown-Attr Extra](http://michelf.com/projects/php-markdown/extra/#markdown-attr) but with some limitations.

From version `2.4.13`, putting Markdown syntax on the same line as the block-level HTML is supported. Prior to this, the HTML tags had to be on separate lines to the Markdown for this to work.

## API Usage

```python
import markdown2
markdown2.markdown('<span markdown="1">_some text_</span>', extras=['markdown-in-html'])  # <span><em>some text</em></span>
# can also use the shorter boolean attribute syntax
markdown2.markdown('<span markdown>_some text_</span>', extras=['markdown-in-html'])  # <span><em>some text</em></span>
```

## command-line usage

    $ cat foo.txt
    <div markdown='1'>
    This is a **bold statement**.
    </div>
    $ markdown2 -x markdown-in-html foo.txt
    <div>
    
    <p>This is a <strong>bold statement</strong>.</p>
    
    </div>

(Return to [[Extras]] page.)