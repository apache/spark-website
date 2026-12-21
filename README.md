# Apache Spark Main Website

This repository captures the main Apache Spark website located at <https://spark.apache.org>. The programming docs under <https://spark.apache.org/docs/> are [in the main Spark repo][main], not here. They are built separately for each release of Spark and then copied to the website under the `docs/` directory.

[main]: https://github.com/apache/spark/tree/master/docs#readme

## Contributing

To contribute changes, build and test the site locally, then submit a pull request with your changes. Unless you are working through the [release guide](./release-process.md), you only need to commit changes to source files (typically Markdown). A [GitHub Actions workflow](.github/workflows/html-push.yml) will generate the corresponding HTML under `site/` and push it for you.

## Building the site locally

Building the site requires Ruby 3.4 (pinned in [`.ruby-version`](./.ruby-version)). We recommend installing it with [rbenv](https://github.com/rbenv/rbenv#installation); Bundler comes with Ruby and will install Jekyll and the remaining dependencies into `.local_ruby_bundle`:

```sh
rbenv install --skip-existing
eval "$(rbenv init -)"  # or add this to your shell profile
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000> in your browser to preview your changes.

### Building the site with Docker

The most reliable way to ensure a compatible environment is to use the official Docker build image from the Apache Spark repository.

If you haven't already, clone the [Apache Spark](https://github.com/apache/spark) repository. Navigate to
the Spark root directory and run the following command to create the builder image:

```
docker build \
  --tag docs-builder:latest \
  --file dev/spark-test-image/docs/Dockerfile \
  dev/spark-test-image-util/docs/
```

Once the image is built, navigate to the `spark-website` root directory, run the script which processes
the Markdown files in the Docker container.

```
.dev/build-docs.sh
```

## Deploying to production

The website is deployed automatically by [ASF Infra][infra]. The deployment configuration is tracked by [.asf.yaml](./.asf.yaml) and is [documented here][asf-docs].

One deployment detail that appears to be critical is the presence of the [`content`](./content/) symlink to `site/`. Even though ASF Infra is [aware of Jekyll][jek], we perhaps do not have the exact setup required for them to automatically use our [Jekyll config](./_config.yml) to understand where the site content lives. Without the `content` symlink, the website will just show a plain directory listing of the files in this repo.

[infra]: https://infra.apache.org
[asf-docs]: https://github.com/apache/infrastructure-asfyaml/tree/main#readme
[jek]: https://github.com/apache/infrastructure-asfyaml/tree/76d241ccef02e5397e10c173ebf04c07525311ea#jekyll_cms
