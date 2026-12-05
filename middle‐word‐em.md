Disables emphasis syntax in the middle of words. By default this is allowed.

# API Usage
```python
import markdown2
# default behaviour
markdown2.markdown('a_b_c')  # a<em>b</em>c
# with the extra enabled
markdown2.markdown('a_b_c', extras={'middle-word-em': False})  # a_b_c
```