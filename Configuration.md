# Overview

This is a proposal for a few `shub` changes, mostly related with how it's configured.

# Goals

* decouple `shub` configuration from legacy scrapyd stuff, so that we can build `shub` nicely and cleanly as we move forward towards Scrapy Cloud next-gen arch (kumo)
* cleaner semantics. why use `[deploy]` if the configuration also applies for all commands
* portability (should work in Linux, Mac & Windows)

# How it works now

`shub` is currently uses a few files for its configuration:

* `~/.netrc` (custom format) for storing auth credentials
* `scrapy.cfg` & `~/.scrapy.cfg` (ini format) for storing the project id and api endpoints. This is a legacy of Scrapyd, whose deploy API is SH based on

# Proposed changes

## Configuration files

The proposal is to change to the following YAML files:

* `scrapinghub.yml`
* `~/.scrapinghub.yml`

Which will share a unique structure:

```yaml
projects:
  default: 33 # default project used when none specified
  prod: 53
  dev: 543
  devbox: vagrant/111111
  devbox-kumo: vagrant/1111112
endpoints: # only used by SH developers
  vagrant: http://vagrant:3333/api
apikeys: # populated by shub login in ~/.scrapinghub.yml (shouldn't put them in scrapinghub.yml)
  default: 0bbf4f0f691e0d9378ae00ca7bcf7f0c
  vagrant: a1aeecc4cd52744730b1ea6cd3e8412a
```

Notes:

* the final configuration will be compiled by merging the home and project YAML files, with the *project one taking precedence*
* `projects` is a mapping from human-friendly names to project ids (or endpoints and project ids) so you can do things like `shub deploy prod` and `shub deploy dev`

# Changes to CLI arguments

## Option -p will be removed

Project option will be removed in favor of specifying the project as mention previously. So instead of doing:

    shub deploy -p 123

You would do:

    shub deploy 123

With the additional advantages of the project specification.

# New usage examples

## deploy command examples

Deploy to current project (defined in `scrapinghub.yml`):

    shub deploy

Deploy to specific project 123:

    shub deploy 123

Deploy to project defined in `scrapinghub.yml`:

    shub deploy prod

Deploy to project defined in alternative endpoint (for SH debug only):

    shub deploy devbox
    shub deploy vagrant/34834

## schedule command examples

Schedule spider in current project:

    shub schedule myspider

Schedule spider in other project (defined in `scrapinghub.yml`):

    shub schedule prod/myspider

# Changes to environment variables

We will deprecate support for `SHUB_APIKEY` but keep it for backwards compatibility

We may also support environment variables using the full YAML configuration path. For example, to define the api that would be:

   `SHUB_APIKEYS_DEFAULT`  

# Version

The old `version` parameter from `scrapy.cfg` will be converted to a single `version` parameter in the YAML file. Here are its possible values:

```yaml
version: AUTO # default. uses GIT or HG depending on whether it detects git or hg repo
version: GIT  # same as GIT in scrapy.cfg
version: HG   # same as HG in scrapy.cfg
```

# Open issues

* `scrapinghub.yml` or `shub.yml` to be consistent with environment variables prefix (`SHUB_`)? 
* should we rename the command from `shub` to `scrapinghub`?