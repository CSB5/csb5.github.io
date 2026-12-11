# MTMS Lab website

### Documentation

Refer to [this documentation](https://csb5.github.io/documentation/) for guidelines on contributing to the website, including how to add blog posts and people, and how to preview the website before deployment.

If you are a website developer, refer to [this documentation for developers](https://csb5.github.io/documentation_developer/) on steps to update content/styles of the pages.

### Blog post elements

Refer to [this page](https://csb5.github.io/elements/) for examples on how to format the text, images and videos in the blog posts.

### Image zoom

Click an unlinked blog image to enlarge it, preserving its aspect ratio, to fit within 80% of the browser viewport width and height. Small images are enlarged beyond their original size. Click again, click the backdrop, or press Escape to close.

The `viewportRatio` option in `js/common.js` controls this size for blog, page, and gallery image zoom. Use a value greater than `0` and at most `1`; set it to `0` to restore the original-size limit and padding-based sizing.
