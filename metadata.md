# `metadata` extra

The `metadata` extra enables parsing out of a leading metadata block in a
markdown file. A metadata block looks like this:

```
---
foo: bar
Another-Key: another value
Key-with-long-value: >
  can be given with this form. Greater than sign, followed by
  a block of intended lines.
A-further-key: some other value.
---
```

The metadata is returned as a dictionary as the `metadata` attribute of the returned HTML:

```
>>> import markdown2
>>> text = """---
... foo: bar
... ---
... 
... *hi*
... """
>>> html = markdown2.markdown(text, extras=["metadata"])
>>> html
u'<p><em>hi</em></p>\n'
>>> html.metadata
{u'foo': u'bar'}
```

This is informed a little bit by [Jekyll's Front Matter](https://github.com/mojombo/jekyll/wiki/YAML-Front-Matter)
and [Python-Markdown's Meta-Data](http://freewisdom.org/projects/python-markdown/Meta-Data). See initial discussion
on [issue #77](https://github.com/trentm/python-markdown2/issues/77).



(Return to [[Extras]] page.)
