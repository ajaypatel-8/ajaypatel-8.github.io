GitHub repo for my personal page, forked from: [repository](https://github.com/niklasbuschmann/contrast). Contains small blog posts for my personal projects along with an about me section and my resume.

To preview locally on this Mac:

```bash
cd ~/Projects/ajaypatel-8.github.io
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
bundle exec jekyll serve --host 127.0.0.1 --port 4000 --livereload
```

Open http://localhost:4000/ (or http://localhost:4000/resume/). Saved changes rebuild automatically. Press Ctrl+C to stop the server. Local previews work independently of GitHub Actions.

Ruby 3.3 and the site's dependencies are installed locally. If dependencies need reinstalling, use `bundle install`; this Mac's compiler currently needs `SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX15.4.sdk bundle install` to use a compatible SDK. Gems and generated output are ignored by Git.
