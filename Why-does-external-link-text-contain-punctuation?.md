While editing this site's markdown, you might come across **_external_ link** text containing punctuation like this:

```markdown
... see [Dart tools.](...)
```

Site pages are postprocessed so that external links become decorated with an "external link" icon, like this:

> ... <img src="https://user-images.githubusercontent.com/4140793/38434409-3e3bcbbe-399c-11e8-84a5-60b6c638fd1c.png" width="130px" style="vertical-align:text-bottom">

The text is **visually more cohesive** when the "external link" icon comes _after_ the punctuation.

We should eventually get the tooling to handle this for us, but for now, you'll have to add the punctuation to the link text manually.