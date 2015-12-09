# Overview

This is a proposal for new `shub` configuration files.

# Goals

* decouple `shub` configuration from legacy scrapyd stuff, so that we can build `shub` nicely and cleanly as we move forward towards Scrapy Cloud next-gen arch (kumo)
* cleaner semantics. why use `[deploy]` if the configuration also applies for all commands
* portability (should work in Linux, Mac & Windows)

# How it works now

`shub` is currently uses a few files for its configuration:

* `~/.netrc` (custom format) for storing auth credentials
* `scrapy.cfg` & `~/.scrapy.cfg` (ini format) for storing the project id and api endpoints. This is a legacy of Scrapyd, whose deploy API is SH based on

# Proposal

## Configuration files

The proposal is to change to the following YAML files:

* `scrapinghub.yml`
* `~/.scrapinghub.yml`

Which will share a unique structure:

```yaml
projects:
  prod: 93
  dev: 112
endpoints:
  vagrant: http://vagrant:3333/api
apikeys:
  default: 0bbf4f0f691e0d9378ae00ca7bcf7f0c
  vagrant: a1aeecc4cd52744730b1ea6cd3e8412a
```

* the final configuration will be compiled from the home and project YAML files, with the *project one taking precedence over the home one*
* `projects` is simply a mapping from human-friendly names to project ids (similar in this regard to deploy targets in scrapyd) so you can do things like `shub deploy prod` and `shub deploy dev`. Aliases would also work with the `-p` argument 
* `endpoints` is completely optional and would be mainly to support SH developers using other API endpoints. It would be possible to override a command line option like `shub deploy -E vagrant`
* `apikeys` should be populated only in `~/.scrapinghub.yml` (although it would work in `scrapinghub.yml` because the format is common and unique. `shub login` and `shub logout` will do the right thing and update `~/.scrapinghub.yml`

## Environment variables

We will keep supporting the current environment variables, only one for now:

* `SHUB_APIKEY`

# What's not well supported

These scenarios were well supported before but no longer are:

* authenticating with different API keys (under the same endpoint). This should be a rare case. If needed, we could add a command line argument `--apikey`

# Open issues

* `scrapinghub.yml` or `shub.yml` to be consistent with environment variables prefix (`SHUB_`)? 
* should we keep environment variables as a fully supported way to configure stuff (and maybe add others in the future) or as backwards compatibility only thing?