# `use-file-vars` extra

The `use-file-vars` extra allows for other extras to be enabled via an Emacs-style *File Variable* line inside the Markdown text. The syntax for File Variables is documented at the [Specifying File Variables](http://www.gnu.org/software/emacs/manual/html_node/emacs/Specifying-File-Variables.html) page of the GNU Emacs Manual. For example, the following line in the Markdown text will enable the [[code-friendly]] and the [[footnotes]] extras:

    <!-- markdown-extras: code-friendly, footnotes -->

The same effect is achieved with this multi-line definition:

    <!--
    Local Variables:
    markdown-extras: code-friendly, footnotes
    End:
    -->

## command-line usage

    $ python markdown2.py -x use-file-vars FOO.txt

## module usage

    >>> markdown2.markdown(text, extras=["use-file-vars"])

(Return to [[Extras]] page.)