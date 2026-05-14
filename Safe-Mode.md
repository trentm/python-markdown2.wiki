The recommended approach for safely and comprehensively sanitising HTML is to use a 3rd party library.

There are a few options around:
- [NH3](https://github.com/messense/nh3)
- [JustHTML](https://github.com/EmilStenstrom/justhtml/)
- [html-sanitizer](https://github.com/matthiask/html-sanitizer/)
- [Bleach](https://github.com/mozilla/bleach) ([deprecated](https://github.com/mozilla/bleach/issues/698))

Example:
```python
import markdown2
import nh3

nh3.clean(markdown2.markdown('<a href="javascript:alert()">Click me</a>'))
# <p><a rel="noopener noreferrer">Click me</a></p>
```

## Built-in safe mode

This library does include a **very limited** "safe mode". This has been a part of the library [since 2007](https://github.com/trentm/python-markdown2/blob/master/CHANGES.md#python-markdown2-1011) and is maintained for now, but may be deprecated in the future if the maintenance burden becomes too high (see [#703](https://github.com/trentm/python-markdown2/issues/703) for some discussion on this).

Example:
```python
import markdown2

markdown2.markdown('<a href="javascript:alert()">Click me</a>', safe_mode='escape')
# <p>&lt;a href="javascript:alert()"&gt;Click me&lt;/a&gt;</p>
markdown2.markdown('<a href="javascript:alert()">Click me</a>', safe_mode='replace')
# <p>[HTML_REMOVED]Click me[HTML_REMOVED]</p>
```

Ultimately, this library's main focus is markdown conversion, not HTML sanitisation. And so whilst every effort is made to ensure safe mode is as safe as possible, it will never be developed or tested nearly as thoroughly as any 3rd party library. Use at your own risk