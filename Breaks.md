# `breaks` extra

The breaks extra, added in [2.4.11](https://github.com/trentm/python-markdown2/blob/master/CHANGES.md#python-markdown2-2411), allows you to control when hard breaks (`<br />`) are inserted into the markdown. This extra includes the functionality of the old [`break-on-newline` extra](https://github.com/trentm/python-markdown2/pull/130) (added in [2.2.0](https://github.com/trentm/python-markdown2/blob/master/CHANGES.md#python-markdown2-220)), which has been kept as an alias of `breaks`.

## Extra options

Two options are provided, both disabled by default:
- `on_newline` (replaces `break-on-newline` extra): replace single newline characters with hard breaks
- `on_backslash`: lines ending in a backslash will have a hard break inserted


## Examples

### `on_newline`
```markdown
When `on_newline` is enabled, there will be a `<br />` tag at the end of this line
But not this one, since it's at the end of the file
```
```html
<p>When <code>on_newline</code> is enabled, there will be a <code>&lt;br /&gt;</code> tag at the end of this line<br />
But not this one, since it's at the end of the file</p>
````

### `on_backslash`
```markdown
This line will have a line break \
But not this one\
Because the backslash has to have a space before it
```
```html
<p>This line will have a line break<br />
But not this one<br />
Because the backslash has to have a space before it</p>
```

## Module usage

```python
markdown2.markdown(your_text, extras={'breaks': {'on_newline': True, 'on_backslash': True}})
```