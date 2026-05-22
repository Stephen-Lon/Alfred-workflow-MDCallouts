# Alfred-workflow-MDCallouts
Markdown Callouts assembled by Alfred

# Note: the flavours of markdown

There are many flavours of, and enhancements to, markdown. See, for example:

[MultiMarkdown](https://fletcherpenney.net/multimarkdown)  
[CommonMark](https://commonmark.org)  
[CriticMarkup](http://criticmarkup.com)  
[GitHub Flavoured Markdown (GFM)](https://github.github.com/gfm)

That means that for any given markdown app you need to know what flavour(s) of markdown it supports.

# An introduction to markdown Callouts (a.k.a. Admonitions or Alerts)

*Note that the manner in which a Callout will be rendered in your markdown app will depend upon the Cascading Style Sheet, or CSS, used by that app*. However, here are some general examples:

A closed Callout:  
<img width="1000" height="63" alt="Closed callout" src="https://github.com/user-attachments/assets/ac3db153-5e07-4ebf-a2ae-13c0c506b835" />


The same Callout when opened:  
<img width="1000" height="84" alt="Opened callout" src="https://github.com/user-attachments/assets/82a38938-f5d6-4267-bd40-c3d3f9bd13be" />


Some markdown apps which support Callouts (for example, Typora) do not provide support for the initial open or closed state, in which case a correctly formatted Callout would look something like this:
<img width="1000" height="83" alt="Unsupported" src="https://github.com/user-attachments/assets/b8b80689-e618-4c9c-a92f-d86fdf6e0c8e" />



# Format supported by this workflow

The Callouts included within this workflow use GitHub Flavoured Markdown: see, for example, [Basic writing and formatting on GitHub](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts). However, you can choose in the workflow configuration whether or not your markdown app supports the initial Callout state. If the box is unchecked the Callout will appear as in the last example above.

# Using the workflow

Use of the workflow is simple. Just type the keyword (<kbd>`mdc`</kbd> by default—but you can change it in the workflow configuration), choose the type of Callout you want and press <kbd>↩︎</kbd>. You will be prompted for the text content of the Callout: type the text and press <kbd>↩︎</kbd>. The formatted Callout will be saved to the clipboard for pasting in your markdown app.

# Note

I have *not* marked the Callouts as “transient” on the clipboard so that you will not lose access to a Callout you have created if you do not use it immediately. You can, of course, delete unwanted clipboard items from Alfred's clipboard history in the usual way by using <kbd>fn⌫</kbd>.
