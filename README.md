# Alfred-workflow-MDCallouts
Markdown Callouts assembled by Alfred

> [!IMPORTANT]
> This workflow is designed for Alfred 6.0 and later. It will not work properly with earlier Alfred versions. If you are using an earlier version of Alfred use the [2026.1 version](https://github.com/Stephen-Lon/Alfred-workflow-MDCallouts/releases/tag/2026.1)  of this workflow.

# Note: the flavours of Markdown

There are many flavours of, and enhancements to, Markdown. See, for example:

[MultiMarkdown](https://fletcherpenney.net/multiMarkdown)  
[CommonMark](https://commonmark.org)  
[CriticMarkup](http://criticmarkup.com)  
[GitHub Flavoured Markdown (GFM)](https://github.github.com/gfm)

That means that for any given Markdown app you need to know what flavour(s) of Markdown it supports.

# An introduction to Markdown Callouts (a.k.a. Admonitions or Alerts)

*Note that the manner in which a Callout will be rendered in your Markdown app will depend upon the Cascading Style Sheet, or CSS, used by that app*. However, here are some general examples:

A closed Callout:  
<img width="1000" height="63" alt="Closed callout" src="https://github.com/user-attachments/assets/7701bf6b-4768-4559-9aa5-78ab39827e9e" />

The same Callout when opened:  
<img width="1000" height="84" alt="Opened callout" src="https://github.com/user-attachments/assets/334e0cc9-ffd8-4f86-a769-6ffebe1d234e" />

Some Markdown apps which support Callouts (for example, Alfred 6 and Typora) do not provide support for the initial open or closed state, in which case a correctly formatted Callout would look something like this:

<img width="1000" height="83" alt="Unsupported" src="https://github.com/user-attachments/assets/6713b6c6-020b-42bf-81fc-b34f97680b1e" />

# Alfred 6 stock Callouts

The workflow identifies the stock Callouts used by Alfred 6 (three kinds are used in this ReadMe). When you use this workflow to create one of those Callouts the workflow will display the raw Markdown text and the rendered Callout side by side, like this:

<img width="950" height="684" alt="MDCAlfred" src="https://github.com/user-attachments/assets/699c801d-3856-4051-96e5-469bb797a44c" />

> [!WARNING]
> If you are using this workflow for Alfred stock Callouts (e.g., in a ReadMe) you *must* disable “Markdown variant supports initial Callout state” in the workflow configuration. If you do not when using an Alfred 6 stock Callout, the workflow will warn you and end.


# Other Callout Formats supported by this workflow

In respect of any Callouts other than Alfred 6 stock Callouts you can:
- generate them using this workflow;
- if your Markdown app supports it, choose to display the initial Callout state (check the relevant box in the workflow configuration).

In both cases the result will be shown, similar to this:

<img width="950" height="686" alt="MDCNonAlfred" src="https://github.com/user-attachments/assets/c22e49aa-be85-4579-9a90-daa96a3608fc" />

> [!NOTE]
> When not using a stock Callout you won't see an icon (unless you edit the raw Markdown text to add one) and, although the raw Markdown is present, the open or closed state will not be rendered.

# Using the workflow

Use of the workflow is simple. Just type the keyword (<kbd>`mdc`</kbd> by default—but you can change it in the workflow configuration), choose the type of Callout you want and press <kbd>↩︎</kbd>. You will be prompted for the text content of the Callout: type the text and press <kbd>↩︎</kbd> (you cannot have paragraphs in a Callout). The result will display the raw Markdown text and the rendered Callout side by side—where you can edit the raw text, see the rendered Markdown update as you do so and, when satisfied, copy the raw Markdown text to the clipboard (using the <kbd>⌘B</kbd> keyboard shortcut if you wish) for use in Alfred (or any other Markdown app that supports it).

If you make a mistake with the formatting in the Markdown raw text that will immediately be apparent in the rendered Markdown window so that you can correct the text. When you have finished <kbd>⎋</kbd> (Escape) will close the whole window.


> [!NOTE]
> I have *not* marked the Callouts as “transient” on the clipboard so that you will not lose access to a Callout you have created if you do not use it immediately. You can, of course, delete unwanted clipboard items from Alfred's clipboard history in the usual way by using <kbd>fn⌫</kbd>.
