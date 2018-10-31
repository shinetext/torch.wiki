A quick guide to adding redirects to the blog.

### 1) Edit the redirects file
- The file is found at [hugo/static/_redirects](https://github.com/shinetext/torch/blob/master/hugo/static/_redirects)
- Click the pencil icon / edit button on the top right of the file to start editing

### 2) Add a new line for the redirect
Each line represents a redirect rule. Add to the bottom of the file a new line that adheres to the following structure:
```
<ORIGINAL URL PATH> <NEW URL PATH> 301
```

For example, if we wanted to redirect from `advice.shinetext.com/articles/old-article-name` to `advice.shinetext.com/articles/new-article-name`, we would add a line like:
```
/articles/old-article-name /articles/new-article-name 301
```

### 3) Save your changes
At the bottom will be a "Commit changes" box. Fill in the title and description that explains what change has just been made. For example:

* _Title_: Adds new redirect rule  
* _Description_: Redirects from /articles/old-article-name to /articles/new-article-name

When ready, click the button to "Commit changes"

### 4) Test your changes
After several minutes, the updates should automatically deploy to our staging environment. You can view the changes at `advice-staging.shinetext.com`. Both `advice-staging.shinetext.com/articles/old-article-name` and `advice-staging.com/articles/new-article-name`, should open up to the new path. 

### 5) Deploy changes to production
Message an engineer to execute this final step.

### Additional reference
https://www.netlify.com/docs/redirects/